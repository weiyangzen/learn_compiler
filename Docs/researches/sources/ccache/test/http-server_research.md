# Research: sources/ccache/test/http-server

## Purpose
This Python script provides a simple file-backed HTTP server for integration tests, extending `SimpleHTTPRequestHandler` with authenticated `PUT` and `DELETE` support.

## Important APIs/Data Structures
- `PUTEnabledHTTPRequestHandler` subclasses `SimpleHTTPRequestHandler` and overrides `do_GET`, `do_HEAD`, `do_PUT`, and `do_DELETE`.
- `_handle_auth` enforces optional Basic authentication by comparing the request header against a precomputed base64 token.
- `_get_best_family` chooses an address family and socket address using `socket.getaddrinfo`, allowing IPv4 or IPv6 binding.
- `run(handler_class, server_class, port, bind)` configures HTTP/1.1 and enters `serve_forever`.
- CLI options include `--basic-auth`, `--bind`, `--directory`, and an optional port.

## Control Flow
At startup the script parses CLI arguments, wraps the handler class with `functools.partial` to embed auth configuration, changes into the serving directory, installs SIGINT/SIGTERM handlers, and calls `run`. Request handling checks auth first for `GET` and `HEAD`, and for `PUT`/`DELETE` it performs authenticated filesystem writes or deletes, returning standard HTTP success or error codes. The process exits cleanly on signals through `on_terminate`.

## Dependencies
It uses only Python standard-library modules such as `argparse`, `base64`, `socket`, `signal`, `http.server`, and `pathlib`.

## Integration Points
The shell test harness exposes this script as `HTTP_SERVER`, and HTTP storage integration tests can launch it in the background as a controllable remote cache endpoint. The matching `http-client` script polls it for readiness, and the auth option supports tests that exercise authenticated HTTP storage.

## Risks
This server is intentionally minimal and not hardened. It writes request bodies directly to translated filesystem paths and treats many filesystem failures as generic HTTP 500 responses. Authentication is Basic auth only, and concurrency/performance characteristics are those of the single-process `HTTPServer`.

## Test/Build Signals
Its role is purely in integration testing. Successful startup, readiness polling via `http-client`, and correct handling of `HEAD`, `PUT`, and `DELETE` requests are the operational signals that matter for HTTP backend tests.
