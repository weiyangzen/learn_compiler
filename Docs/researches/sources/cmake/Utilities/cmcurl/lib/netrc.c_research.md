# Research: sources/cmake/Utilities/cmcurl/lib/netrc.c

## Purpose
Parses `.netrc` credential files for curl. It loads the file into memory, tokenizes it with quoted-string support, walks a small state machine to match a host and optional login, and returns discovered login/password credentials.

## Important APIs/Data Structures
- `enum host_lookup_state`: parser states `NOTHING`, `HOSTFOUND`, `HOSTVALID`, and `MACDEF`.
- `enum found_state`: tracks whether the parser expects a login or password token.
- `struct netrc_state`: bundled parser state including current login/password, found bits, current state, completion flag, and whether the caller requested a specific login.
- `struct store_netrc` from `netrc.h`: persistent file buffer/cache plus loaded flag and filename storage.
- Public APIs: `Curl_parsenetrc()`, `Curl_netrc_strerror()`, `Curl_netrc_init()`, and `Curl_netrc_cleanup()`.

## Control Flow
- `Curl_parsenetrc()` resolves the file path. It honors an explicit file path, otherwise checks `NETRC`, `HOME`, POSIX passwd APIs, and on Windows falls back from `.netrc` to `_netrc`.
- `parsenetrc()` lazily loads the file once into `store->filebuf` using `file2memory()`, then iterates line by line and token by token until the desired machine/default stanza is resolved or the file ends.
- `netrc_get_token()` tokenizes whitespace-delimited or quoted strings, handles escape sequences inside quotes, and uses `MACDEF` state to skip macro bodies until newline termination.
- `netrc_handle_token()` and `netrc_hostvalid()` implement the main semantic state machine: detect `machine`, `default`, `login`, and `password`, collect credentials, and stop when the requested host/login combination has enough data.
- `netrc_finalize()` converts parser state into outward-facing `loginp`/`passwordp`, synthesizes an empty password when appropriate, and clears the cached file buffer on parse errors.

## Dependencies
- Uses `curlx_dynbuf` for both whole-file storage and token assembly.
- Depends on `Curl_get_line()` for newline-normalized file reads and on string helpers from `strcase.h` and `curlx/strparse.h`.
- Uses filesystem and environment helpers from `curlx/fopen.h`, `curl_getenv`, `curl_maprintf`, and optionally POSIX passwd APIs.

## Integration Points
- Consumed by credential setup paths that need machine-specific authentication material without prompting the caller.
- `store_netrc` allows repeated parses to reuse a cached file image until an error invalidates it.
- Error reporting integrates through the `NETRCcode` enum and `Curl_netrc_strerror()`.

## Risks
- Parsing is intentionally permissive around defaults and missing passwords; subtle host/login combinations can still return a password even when the requested login never matched.
- The parser treats syntax errors and out-of-memory differently and clears the cached file buffer on failure, so repeated failures can force reloads.
- File loading strips comment lines at read time, which means later tooling cannot reconstruct original file positions from the cached buffer.
- Limits such as `MAX_NETRC_LINE`, `MAX_NETRC_FILE`, and `MAX_NETRC_TOKEN` guard memory growth but can reject unusual inputs.

## Test/Build Signals
- Entire implementation is disabled under `CURL_DISABLE_NETRC`.
- Inline comments reference `@unittest: 1304` for `Curl_parsenetrc()`, indicating direct unit coverage exists for the public parser API.
- Platform-specific build paths exist for POSIX passwd lookup and Windows `_netrc` fallback.
