# Research: sources/cmake/Utilities/cmcurl/lib/curlx/inet_ntop.h

## Purpose
- Declares or aliases the portable `curlx_inet_ntop` helper.

## Important APIs/Data Structures
- When native support exists, defines `curlx_inet_ntop(...)` as a macro around `inet_ntop`, with an Amiga-specific cast variant.
- Otherwise declares `char *curlx_inet_ntop(int af, const void *src, char *buf, size_t size);`.

## Control Flow
- Entire behavior is compile-time selection based on `HAVE_INET_NTOP` and target quirks like `__AMIGA__`.

## Dependencies
- Includes `curl_setup.h` and, when available, standard networking headers such as `<netinet/in.h>`, `<sys/socket.h>`, and `<arpa/inet.h>`.

## Integration Points
- Lets callers use one symbol regardless of whether the system supplies the function or cmcurl must compile its fallback.

## Risks
- Macro aliasing means debuggers and call traces may show native `inet_ntop` instead of `curlx_inet_ntop` on supported platforms.
- Semantics can differ slightly between native and fallback implementations.

## Test/Build Signals
- Needs build coverage with and without `HAVE_INET_NTOP`.
- No local tests are declared in the header.

