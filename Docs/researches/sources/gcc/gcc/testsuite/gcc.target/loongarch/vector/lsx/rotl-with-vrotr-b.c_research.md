# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/rotl-with-vrotr-b.c

## Purpose
This file checks that byte-wide vector rotate-left idioms are recognized and lowered using LSX rotate-right plus negation instructions. It is a macro wrapper around the shared `rotl-with-vrotr-w.c` implementation.

## Important APIs/Data Structures
The file defines `TYPE char` and includes `rotl-with-vrotr-w.c`, which supplies vector type `V`, globals `a`, `b`, `c`, and test functions `test` and `test2`. The main harness checks are `scan-assembler-times "vrotr\\.b" 2` and `scan-assembler-times "vneg\\.b" 1`.

## Control Flow
All executable logic comes from the included file: one scalar-count rotate expression in `test` and one per-lane rotate expression in `test2`. This wrapper only specializes the element width.

## Dependencies
The file depends on `rotl-with-vrotr-w.c` for its actual code and on the GCC testsuite harness for assembly inspection. It is compiled with `-O2 -mlsx -fno-vect-cost-model`.

## Integration Points
This file checks combine and instruction-selection logic for vector rotate idioms on 8-bit lanes. It also demonstrates the testsuite pattern of reusing one generic body across multiple element widths.

## Risks
Because the body is included from another file, a change there affects all width-specialized wrappers at once. The test is also tied to a specific lowering strategy using `vrotr` plus `vneg`.

## Test/Build Signals
The file is compile-only. The expected assembly must contain two `vrotr.b` instructions and one `vneg.b`.
