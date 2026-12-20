# Отчет по ДЗ 5

Я нарешал на **10**

Во всех командах ниже:

```bash
U=http://127.0.0.1:8000/mcp
H=(--header "Content-Type: application/json" --header "Accept: application/json, text/event-stream")
P=(--header "MCP-Protocol-Version: 2025-11-25")
```

`Accept` должен содержать и `application/json`, и `text/event-stream` (так требует Streamable HTTP транспорт). После `initialize` во все запросы добавляю заголовок `MCP-Protocol-Version` с согласованной версией.

## 4. Готовый инструмент на localhost

Сервер: `.venv/bin/python server.py --host 127.0.0.1 --port 8000`

- `initialize`: моя команда и ответ

```
$ curl --include --silent "${H[@]}" --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-client","version":"1.0"}}}' $U
HTTP/1.1 200 OK
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

Сервер вернул ту же версию `2025-11-25`, ее и передаю дальше.

- `notifications/initialized`: моя команда и HTTP-статус

```
$ curl --include --silent "${H[@]}" "${P[@]}" --data '{"jsonrpc":"2.0","method":"notifications/initialized"}' $U
HTTP/1.1 202 Accepted
content-type: application/json
content-length: 0
```

Это уведомление, поэтому `id` нет, и в ответ пустое тело с HTTP 202.

- `tools/list`: моя команда и ответ

```
$ curl --include --silent "${H[@]}" "${P[@]}" --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' $U
HTTP/1.1 200 OK
content-type: application/json

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

- `tools/call`: моя команда и ответ

```
$ curl --include --silent "${H[@]}" "${P[@]}" --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}' $U
HTTP/1.1 200 OK
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы: у `ping` схема `{"type":"object","properties":{}}`, поля `required` нет. Значит аргументов нет вообще, и в `tools/call` передаю `"arguments": {}`. Имя инструмента беру из поля `name`.

## 6. Поиск аудитории на localhost

Код (`starter/tools.py`):

```python
def lookup_club_room(club_id: str) -> str:
    """Найти аудиторию клуба по точному идентификатору"""
    for club in SCHEDULE:
        if club["club_id"] == club_id:
            return club["room"]
    return "Клуб не найден"
```

Регистрация в `starter/server.py`: `from tools import lookup_club_room, ping` и `mcp.tool()(lookup_club_room)` рядом с `ping`.

- Вывод тестов:

```
$ .venv/bin/python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

- Список инструментов после регистрации поиска (после того же `initialize` и `notifications/initialized`):

```
$ curl --include --silent "${H[@]}" "${P[@]}" --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' $U
HTTP/1.1 200 OK
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

- Мои вызовы для `orbit` и `ORBIT` и оба результата (`"isError":false` в обоих):

```
$ curl --include --silent "${H[@]}" "${P[@]}" --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' $U
HTTP/1.1 200 OK
content-type: application/json

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}

$ curl --include --silent "${H[@]}" "${P[@]}" --data '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' $U
HTTP/1.1 200 OK
content-type: application/json

{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ноутбуке

По условию вместо ВМ можно взять свой ноутбук. Запускал на MacBook в Docker Desktop.

`starter/Dockerfile`:

```dockerfile
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY server.py tools.py schedule.json ./

EXPOSE 8000
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

- Мои команды сборки и запуска:

```bash
cd starter
docker build -t clubs-mcp .
docker run -d --name clubs-mcp -p 127.0.0.1:8000:8000 clubs-mcp
```

Внутри контейнера сервер слушает `0.0.0.0:8000`, снаружи порт опубликован только на `127.0.0.1:8000`.

- Вывод одного сеанса: `docker ps`, список инструментов и вызов поиска с результатом (скриншот: [screenshots/docker_demo.png](screenshots/docker_demo.png)):

```
+ docker ps
CONTAINER ID   IMAGE       COMMAND                  CREATED              STATUS              PORTS                      NAMES
56ecf74e6e9a   clubs-mcp   "python server.py --…"   About a minute ago   Up About a minute   127.0.0.1:8000->8000/tcp   clubs-mcp

+ curl --include --silent --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-client","version":"1.0"}}}' http://127.0.0.1:8000/mcp
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:56:16 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

+ curl --include --silent --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --header 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"notifications/initialized"}' http://127.0.0.1:8000/mcp
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 13:56:16 GMT
server: uvicorn
content-type: application/json
content-length: 0

+ curl --include --silent --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --header 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' http://127.0.0.1:8000/mcp
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:56:16 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

+ curl --include --silent --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --header 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' http://127.0.0.1:8000/mcp
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:56:16 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу (без секретов):

  VS Code + GitHub Copilot Chat, режим Agent (модель выбрал Copilot Fusion: MAI Code 2 Flash). Сервер работает в Docker-контейнере на ноутбуке из раздела 8. В VS Code он добавлен через `MCP: Add Server` → HTTP, конфиг `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "my-mcp-server-14c3eaa5": {
      "type": "http",
      "url": "http://127.0.0.1:8000/mcp",
      "tools": ["*"]
    }
  }
}
```

- Запись диалога: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ (скриншот: [screenshots/assistant_dialog.png](screenshots/assistant_dialog.png)):

  1. Вопрос: «привет робот! Где встречается клуб с идентификатором orbit?» (имя функции не называл)
  2. Вызов: `lookup_club_room` с сервера `my-mcp-server-14c3eaa5 (MCP Server)`
  3. Аргументы (Input): `{"club_id": "orbit"}`
  4. Результат (Output): `Б-204`
  5. Ответ ассистента: «Клуб с идентификатором `orbit` находится в аудитории **Б-204**.»

![диалог с ассистентом](screenshots/assistant_dialog.png)
