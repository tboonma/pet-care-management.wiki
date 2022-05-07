# Pat Care Management API
Welcome to the Pet Care Management Web API! Our API is based on JSON-based API.

## Common Components
### Response status codes  
|Status code|Description| 
|:----------|-----------| 
|200 OK | The request succeeded.|  
|201 Created | The request succeeded, and a new resource was created as a result.|  
|202 Accepted | The request has been received but not yet acted upon.|  
|400 Bad Request |  the server could not understand the request because of invalid syntax| 
|401 Unauthorized | the request has not been applied because the server requires user authentication.|
|403 Forbidden |  the client request has been rejected because the client does not have rights to access the content. |
|404 Not Found | The server can not find the requested resource.|
|500 Internal Server Error | The server has encountered a situation it does not know how to handle.|
### Required Request headers
```
Authentication: bearer access token
Content-type: application/json
```

## Request Examples
### Get all pets in service
**Request:** `GET /api/all-in-service`   
**Header:** basic header described above   
**Response status code:** `200`   
**Response Body:**   
```
{

}
```