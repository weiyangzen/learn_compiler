# Research: sources/gcc/gcc/testsuite/gcc.dg/complete-port.c

## Purpose
This file is a GCC testsuite directive-driven GCC regression case for `complete-port.c`. Its primary harness contract is link under DejaGnu. The visible executable or macro entry surface centers on foo, dfoo, discard, ddiscard, main.

## Important APIs/data structures
- Function-like entry points or invoked helpers: foo, dfoo, discard, ddiscard, main.
- File-scope objects or declarative anchors: return, idx.
- Attributes exercised directly: __unused__.

## Control flow
Interesting behavior is reached through foo, dfoo, discard, ddiscard, main. Visible control constructs include 3 `return`.

## Dependencies
Direct includes: <stddef.h>. Attribute syntax participates via __unused__.

## Integration points
`dg-do` contributes link. The path `sources/gcc/gcc/testsuite/gcc.dg/complete-port.c` is integrated through standard `gcc.dg` directive-driven compilation or execution.

## Risks
Attribute parsing and propagation are involved, which makes the result sensitive to front-end semantic changes.

## Test/build signals
Build/test signal summary: 96 source lines, 1589 bytes, 1 `dg-do` markers, attribute coverage, directive-driven gcc.dg coverage.
