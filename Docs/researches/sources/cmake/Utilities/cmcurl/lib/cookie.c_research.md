# Research: sources/cmake/Utilities/cmcurl/lib/cookie.c
## Purpose
Implements libcurl's in-memory cookie jar, parser, matcher, loader, and serializer for HTTP cookies and Netscape cookie files. It is responsible for enforcing cookie limits, domain/path rules, prefix semantics, expiration, and thread-safe access through curl's share locking.

## Important APIs/Data Structures
Key exported entry points are `Curl_cookie_add()`, `Curl_cookie_getlist()`, `Curl_cookie_init()`, `Curl_cookie_loadfiles()`, `Curl_cookie_list()`, `Curl_flush_cookies()`, `Curl_cookie_clearall()`, `Curl_cookie_clearsess()`, and `Curl_cookie_run()`. Internally, cookies are bucketed with `cookiehash()` into `CookieInfo.cookielist[]`, and helpers such as `parse_cookie_header()`, `parse_netscape()`, `replace_existing()`, `remove_expired()`, and `get_netscape_format()` define the lifecycle.

## Control Flow
Incoming cookies go through either HTTP header parsing or Netscape-file parsing, then prefix checks, public-suffix checks, expiration cleanup, replacement logic, and finally insertion into a hashed linked-list bucket. Outgoing lookup removes expired entries first, filters by secure context, domain, and path, then sorts matches so more specific cookies are emitted first. Persistence uses `cookie_load()` to read line-by-line and `cookie_output()` to atomically rewrite jar files through `Curl_fopen()`.

## Dependencies
The file depends heavily on `cookie.h`, `urldata.h`, `llist.h`, `curl_share.h`, `curl_get_line.h`, `curl_fopen.h`, `curl_memrchr.h`, `parsedate.h`, and string helpers from `curlx`. Optional security policy depends on `psl.h`/`USE_LIBPSL`.

## Integration Points
This code touches request assembly through `Curl_cookie_getlist()`, response processing through `Curl_cookie_add()`, and session/file lifecycle through `Curl_cookie_loadfiles()` and `Curl_flush_cookies()`. It also relies on `connectdata` state to determine whether a context is secure and on the share subsystem to serialize cookie access across handles.

## Risks
Cookie handling is full of interoperability exceptions: permissive octet acceptance, synthetic default paths, secure-prefix checks, localhost exceptions, and public-suffix fallback behavior when PSL is unavailable. The replacement and overlay rules are subtle, especially the secure-cookie overlay restriction and the preference for live cookies over file-loaded cookies. Large cookie sets can also stress sorting and header-length caps even though the file enforces send and receive limits.

## Test/Build Signals
The file is compiled only when both HTTP and cookies are enabled. It encodes several concrete bounds worth testing: `MAX_COOKIE_LINE`, `MAX_NAME`, `MAX_SET_COOKIE_AMOUNT`, `MAX_COOKIE_HEADER_LEN`, and `MAX_COOKIE_SEND_AMOUNT`. Behavior is also feature-sensitive: `USE_LIBPSL` changes domain acceptance, and cookie file handling exercises `Curl_get_line()` and temp-file persistence through `Curl_fopen()`.
