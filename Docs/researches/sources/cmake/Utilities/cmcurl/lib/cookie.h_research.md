# Research: sources/cmake/Utilities/cmcurl/lib/cookie.h
## Purpose
Defines the cookie data model, operational limits, and exported cookie-jar API used by HTTP request/response handling. It is the contract for storing cookies in libcurl state and retrieving them for outgoing requests.

## Important APIs/Data Structures
`struct Cookie` stores name/value, canonical path, domain, expiration, creation time, and behavior bits such as `tailmatch`, `secure`, `httponly`, and prefix flags. `struct CookieInfo` owns the hash buckets, next-expiration tracking, cookie count, and session-state bits. Exported APIs include `Curl_cookie_add()`, `Curl_cookie_getlist()`, `Curl_cookie_clearall()`, `Curl_cookie_clearsess()`, and the file/session helpers enabled when cookies are compiled in.

## Control Flow
The header itself has no runtime flow, but it defines the object graph used by `cookie.c`: add/lookup operations traverse hashed linked lists, and session/file helpers are compiled either as real functions or as no-op macros. The compile-time fallback macros are important because higher layers can call cookie operations without surrounding feature checks.

## Dependencies
It includes `curl_setup.h` and `llist.h`, and forward-declares `Curl_easy` and `connectdata`. The list node embedding inside `struct Cookie` couples it directly to curl's intrusive linked-list utilities.

## Integration Points
This header is consumed by HTTP protocol code, share-lock code, and cookie persistence code. The constants here also shape externally visible behavior such as how many `Set-Cookie` headers a response can influence and how many cookies can be sent back on a request.

## Risks
The structures expose mutable state that must stay synchronized with list membership and expiration counters. Compile-time no-op macros are convenient, but they can hide feature loss if callers assume cookie support is present.

## Test/Build Signals
`CURL_DISABLE_HTTP` or `CURL_DISABLE_COOKIES` replace several functions with stubs/macros, which is a strong build signal. The header also codifies user-visible limits and RFC-derived assumptions, making it a good source for boundary-condition test cases.
