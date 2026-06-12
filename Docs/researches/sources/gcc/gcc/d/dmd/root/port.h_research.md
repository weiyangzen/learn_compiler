# Research: sources/gcc/gcc/d/dmd/root/port.h

## Purpose
Collects host-portability helpers that hide system/compiler differences behind a narrow API for byte order, string comparison/casing, float-range checks, and raw integer writes.

## Important APIs/data structures
Defines `utf8_t` and struct `Port` with `memicmp`, `strupr`, float-literal range checks, endian read/write helpers for words/longs, and `valcpy`.

## Control flow
Other front-end components call these stateless helpers whenever they need portable byte manipulation or platform-sensitive string/float behavior, instead of scattering `#ifdef` logic through semantic and lexer code.

## Dependencies
Depends on `dsystem.h` and `dcompat.h`.

## Integration points
`tokens.h` uses `utf8_t` in token payloads. Endian helpers and range checks support lexer/parser/constant handling paths elsewhere in the front-end.

## Risks
This is a low-level portability seam. Incorrect endian or range behavior would corrupt token/string parsing or binary data handling in ways that are difficult to diagnose at the call site.

## Test/build signals
Signals include consistent case-insensitive comparisons, correct endian serialization, and correct rejection/acceptance of floating literals at host limits.
