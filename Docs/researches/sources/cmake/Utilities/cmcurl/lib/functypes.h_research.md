# Research: sources/cmake/Utilities/cmcurl/lib/functypes.h

## Purpose
Normalizes platform-specific `send()` and `recv()` function signatures through preprocessor macros so the rest of curl can declare callback pointers and wrappers without scattering ABI conditionals.

## Important APIs/Data Structures
- Receive-side macros:
  - `RECV_TYPE_ARG1` through `RECV_TYPE_ARG4`
  - `RECV_TYPE_RETV`
- Send-side macros:
  - `SEND_TYPE_ARG1` through `SEND_TYPE_ARG4`
  - `SEND_TYPE_RETV`
  - `SEND_NONCONST_ARG2` for platforms whose `send` lacks `const`

## Control Flow
- No runtime control flow; selection is entirely compile-time:
  - Windows sockets map to `SOCKET`, `char *`, `int`, `int`
  - Amiga variants customize both send and recv signatures
  - default fallback uses POSIX-like `int`, `void *`, `size_t`, `int`, `ssize_t`

## Dependencies
- Platform feature macros such as `USE_WINSOCK` and `__AMIGA__`
- Surrounding headers that define `SOCKET`, `ssize_t`, and related types

## Integration Points
- Included by networking code that needs portable function-pointer declarations for socket send/receive hooks.
- Helps align callback signatures with system APIs in transport filters and socket wrappers.

## Risks
- Signature mismatches here can become subtle compile warnings, UB via wrong function-pointer casts, or data truncation on platforms with unusual socket ABIs.
- The macros are globally named and simple, so they rely on include-order discipline and consistent platform macro definitions.

## Test/Build Signals
- Primary signal is build portability across Windows, Amiga, and POSIX targets.
- Failures usually surface as compiler type errors or warnings in network modules rather than in this header itself.
