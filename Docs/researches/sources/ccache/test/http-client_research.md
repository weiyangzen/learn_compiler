# Research: sources/ccache/test/http-client

## Purpose
This Python script is a tiny readiness client for the test HTTP server, used to poll until an asynchronously launched server becomes reachable.

## Important APIs/Data Structures
- `run(url, timeout, basic_auth)` sends repeated HTTP `HEAD` requests until one succeeds or the timeout expires.
- Optional basic auth credentials are base64-encoded and attached as an `Authorization` header.
- CLI arguments are parsed with `argparse`: `url`, `--timeout/-t`, and `--basic-auth/-B`.

## Control Flow
The script builds a `urllib.request.Request` using the `HEAD` method, optionally attaches Basic auth, and loops until `urllib.request.urlopen` succeeds. On failure it prints the reason, checks whether the deadline has passed, and sleeps for 0.5 seconds before retrying. The CLI entry point parses arguments and forwards them to `run`.

## Dependencies
It depends only on Python standard-library modules: `base64`, `sys`, `time`, and `urllib.request`.

## Integration Points
The shell test harness exports `HTTP_CLIENT` as `${ABS_ROOT_DIR}/http-client`, and HTTP-related test suites can call it after backgrounding `http-server` to wait for readiness before making assertions. The optional auth path aligns with the server’s `--basic-auth` option.

## Risks
This tool assumes a successful `HEAD` is the correct readiness signal; servers that reject `HEAD` would appear down. It also treats all `URLError` instances the same, so auth failures or protocol mismatches can look like transient startup issues until timeout.

## Test/Build Signals
Its main signal is deterministic orchestration of HTTP integration tests, especially `remote_http`. Since it is standard-library-only, any execution failures usually indicate environment or server startup problems rather than dependency issues.
