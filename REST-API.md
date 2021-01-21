## Посылка события

**POST /v1/events/**

Content-Type: application/json

```json
{
   "device_id": 1,
   "rfid": "string"
}
```
ответ:
успех(нашли соотв метку в бд)

200 OK
```json
{
    "device_id": 1,
    "status": "ok"
}
```

нет записи в бд:

401 Forbidden
```json
{
    "device_id": 1,
    "status": "fail"
}
```

// TODO задокументировать остальные ресты (на получение/апдейт меток/сотрудников)