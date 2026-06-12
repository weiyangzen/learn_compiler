# Research: sources/cmake/Utilities/cmcurl/lib/pop3.h

## Purpose
`pop3.h` is the minimal internal declaration surface for POP3 support. It exposes the protocol descriptor used by the scheme registry and transfer engine.

## Important APIs/Data Structures
- `extern const struct Curl_protocol Curl_protocol_pop3;` is the single exported symbol, gated behind `!CURL_DISABLE_POP3`.

## Control Flow
- The header itself has no flow logic. It exists so other internal modules, especially the protocol registry, can reference the POP3 handler without including implementation details.

## Dependencies
- Depends on `struct Curl_protocol`, declared in other internal headers.
- Symbol availability depends on POP3 being enabled in the build.

## Integration Points
- `protocol.c` includes this header and attaches `Curl_protocol_pop3` to both `pop3` and `pop3s` schemes.
- Any internal code that needs the POP3 protocol descriptor can include this header instead of the full implementation.

## Risks
- Because the interface is so small, most behavioral coupling is implicit: changes to `Curl_protocol_pop3` fields in the implementation can affect the registry and transfer engine without any header changes.

## Test/Build Signals
- Compile-time signal is straightforward: the symbol exists only when POP3 is enabled.
- No header-local tests exist; correctness is enforced through build linkage and protocol integration tests.
