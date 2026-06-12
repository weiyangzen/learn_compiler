# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/va-arg-21.c

## Purpose
This file is a GCC testsuite regression case whose primary contract is `run` for `va-arg-21.c` under DejaGnu. It emphasizes runtime correctness after optimization and calling-convention lowering, using small self-checking code paths that abort on mismatches. The executable surface is centered on va_end, main.

## Important APIs/data structures
- Function definitions under test: va_end, main.
- Preprocessor fixtures: __attribute__.
- Attributes exercised directly: __format__ (__printf__, 1, 2.

## Control flow
Interesting behavior is reached through va_end, main. Visible control constructs include 1 `if`. The file also contains 1 `case` labels. Most execute cases end in `abort()` or normal return, so runtime success is encoded as immediate self-checking rather than external output comparison.

## Dependencies
Direct includes: <stdarg.h>, <stdio.h>, <stdlib.h>. Library-facing calls present in the source: abort, exit, malloc, vprintf.

## Integration points
The testsuite path `sources/gcc/gcc/testsuite/gcc.c-torture/execute/va-arg-21.c` integrates this file as an executable regression: GCC builds and runs the program, and success is defined by exiting normally without hitting `abort()`.

## Risks
Attribute parsing or propagation is involved, which makes the case sensitive to front-end semantic changes. Flexible, zero-length, or boundary-sized objects appear in the source, which can expose extension-specific layout differences.

## Test/build signals
Build/test signal summary: 48 source lines, 1119 bytes, attribute parsing coverage, self-checking runtime participation.
