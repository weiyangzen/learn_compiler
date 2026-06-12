# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_net.h

## Purpose
This header abstracts byte-order conversion helpers so nghttp2 can use standard networking APIs on POSIX and inline fallbacks on Windows without depending on `ws2_32`.

## Important APIs/Data Structures
- Includes platform headers when available: `<arpa/inet.h>` and `<netinet/in.h>`.
- On `WIN32`, defines inline replacements for:
  - `htonl`
  - `htons`
  - `ntohl`
  - `ntohs`
- Uses `STIN` to normalize inline syntax across MSVC and other Windows compilers.

## Control Flow
- The non-Windows path has no custom code and relies on system headers.
- The Windows path manually packs and unpacks integers byte-by-byte into big-endian order, returning converted values by value.

## Dependencies
- Includes public `nghttp2/nghttp2.h` for fixed-width integer types.
- Controlled by feature macros and `WIN32`.

## Integration Points
- `nghttp2_helper.c` uses these functions for frame field serialization and parsing.
- The header keeps higher-level code portable by hiding the Windows socket-library dependency issue.

## Risks
- The inline fallbacks must match the semantics of standard byte-order functions exactly; mistakes would corrupt on-wire framing.
- Because the file defines common function names on Windows, include order and macro conditions must avoid conflicting declarations from other networking headers.

## Test/Build Signals
- Cross-platform build coverage is the primary signal here, especially Windows builds where the inline definitions are active.
- Runtime validation comes indirectly from frame encoding/decoding tests that would fail if byte order conversion were wrong.
