# Overview
### Web and Hypertext
### URL, HTTP and HTML
### REST

# Specifications
### Query String
* as URI Component
* `application/x-form-urlencoded` (key=value&...)
* Complex Structure (Array, Nested Object)
  * Spring & WAS: `SearchDTO`
  * Express.js: `req.query`, `querystring`, `qs`

### Payload Body
* Method Semantics
* `Content-Length: 0`
  * Spring & WAS: `@RequestBody SearchDTO`
  * Express.js: `req.body`, `body-parser`, `Content-Type`

# Security
### XSS
* Scenario

### CSRF
* Scenario
* Prevent Technics: `token`
* Safe Methods: GET(?)

### TLS

# Practices
with **Ajax**

| Method | Query | Body | Usecase | Note |
| - | :-: | :-: | - | - |
| GET | Used | ~~not Used~~ | Search, Minimized Response| |
| POST | ~~not Used~~ | Used | Create Resource, Call Function | |
| PUT | | | | |
| DELETE | | | | |

# (TODO)
### Query String
#### Complex Structure
```javascript
/* Parameter List */
search.xxx.yyy=1
search.xxx.yyy=2
search.zzz=3
```
```javascript
/* qs */
// qs.config()...
```
```java
/* BeanWrapper */
@Data
class SearchDTO {
  Xxx xxx;
  int zzz;

  class Xxx {
    int[] yyy;
  }
}
```

#### Client Library (User-Agent)
```javascript
/* Axios */
const params = { username, password }
axios.get('endpoint', params).then(...)  // GET  + Query
axios.post('endpoint', params).then(...) // POST + Body (application/json)

const searchParams = new URLSearchParams(params)
axios.get('endpoint', { data: params }).then(...)  // GET  + Body (ignored by XMLHttpRequest.send)
axios.post('endpoint', searchParams).then(...)     // POST + Body (application/x-www-form-urlencoded)
axios.post('endpoint?' + searchParams).then(...)   // POST + Query (without Body)
axios.post('endpoint', null, { params }).then(...) // POST + Query (without Body)

// https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/send
// https://github.com/axios/axios#request-config
// https://github.com/axios/axios/blob/master/lib/adapters/xhr.js#L120
// https://github.com/axios/axios/blob/master/lib/helpers/buildURL.js#L34
// https://github.com/axios/axios/blob/master/lib/defaults.js#L50
```


