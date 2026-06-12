# Research: sources/gcc/libcc1/status.hh

## Purpose
This header defines libcc1’s minimal status type. It gives the transport, marshalling, and RPC layers a shared boolean-like success/failure contract without bringing in richer error machinery.

## Important APIs/Data Structures
- Enum `cc1_plugin::status` with values:
  - `FAIL = 0`
  - `OK = 1`

## Control Flow
1. Low-level operations return `OK` or `FAIL`.
2. Callers chain checks with boolean-style `if (!foo())` patterns throughout libcc1.
3. Higher layers collapse diverse I/O, decode, allocation, and callback problems into this single result type.

## Dependencies
- No external dependencies beyond the C++ language itself.
- Included broadly by transport, marshalling, RPC, and connection code.

## Integration Points
- Forms the common return type for `connection`, `marshall`, and `rpc` helpers.
- Enables concise short-circuiting in both GDB-side and plugin-side code.

## Risks
- It intentionally discards error detail, which makes debugging protocol failures harder.
- Because it is integer-compatible, accidental mixing with unrelated booleans or ints is easy.

## Test/Build Signals
- Header-level build signal: virtually every libcc1 source includes this transitively.
- Runtime signal is indirect; a large fraction of libcc1 error propagation depends on consistent interpretation of `OK` and `FAIL`.
- Any expansion to richer diagnostics would require broad API changes because this enum is ubiquitous.
