# Research: sources/cmake/Utilities/cmcurl/lib/netrc.h

## Purpose
Declares curl's internal `.netrc` parsing interface and the small cache object used to store a loaded netrc file between lookups.

## Important APIs/Data Structures
- `struct store_netrc`: contains `filebuf`, `filename`, and a `loaded` flag for cached file contents.
- `typedef enum NETRCcode`: result space with `NETRC_OK`, `NETRC_NO_MATCH`, `NETRC_SYNTAX_ERROR`, `NETRC_FILE_MISSING`, and `NETRC_OUT_OF_MEMORY`.
- Public declarations: `Curl_netrc_strerror()`, `Curl_netrc_init()`, `Curl_netrc_cleanup()`, and `Curl_parsenetrc()`.
- The comment on `Curl_parsenetrc()` documents the two search modes: host-only credential lookup or host-plus-specific-login password lookup.

## Control Flow
- No runtime logic lives in the header.
- When `CURL_DISABLE_NETRC` is set, `Curl_netrc_init` and `Curl_netrc_cleanup` are replaced with empty macros and the parser API is removed.

## Dependencies
- Includes `curl_setup.h` and, when enabled, `curlx/dynbuf.h` because `store_netrc` embeds a `dynbuf`.
- Depends on callers passing allocated `loginp` and `passwordp` pointers according to the documented contract.

## Integration Points
- `netrc.c` implements every declared symbol.
- Credential lookup code uses `store_netrc` to keep parser state across multiple `Curl_parsenetrc()` calls.
- The `NETRCcode` enum provides the error vocabulary used by higher-level auth logic.

## Risks
- The API contract is pointer-sensitive: the meaning of `*loginp` changes parser behavior, and `*passwordp` must start as an allocated empty string or `NULL`-equivalent according to the caller contract.
- `filename` is present in `store_netrc` but not manipulated in the listed implementation, so callers must not assume it is maintained automatically.

## Test/Build Signals
- Feature gating under `CURL_DISABLE_NETRC` is the primary build signal.
- The detailed parser contract comment is important because the header is the only local documentation of the search semantics.
- No tests or unit annotations are embedded directly in the header.
