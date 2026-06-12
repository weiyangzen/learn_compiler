# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/calling-convention-10.c

## Purpose
This compile-only ABI micro-test uses `check-function-bodies` to pin down exact prologue/epilogue shape for small floating / half-floating vector returns and spills under the LP64 integer-only ABI.

## Important APIs/Data Structures
- The file includes `def.h` and instantiates only a handful of representative `DEF_RET1_ARG*` cases.
- Multi-line comment blocks above each instantiation are the actual regex oracle consumed by `check-function-bodies`.
- The chosen cases cover both trivial `ret` cases and stack-spilling cases with explicit `sd`/`ld` sequences.

## Control Flow
Each representative function body is matched against the regex comment directly above its macro invocation. Success therefore depends on exact stack allocation, spill ordering, reload ordering, and return instruction shape, not just broad instruction counts.

## Dependencies
- Includes "def.h".
- Uses `LP64 integer-only ABI` settings through the DejaGnu compile options.
- Relies on the GCC testsuite `check-function-bodies` framework rather than `scan-assembler-times`.

## Integration Points
These files are precision spot-checks that complement the broader count-based ABI tests in `calling-convention-1.c` through `calling-convention-7.c`. They exist to catch body-shape regressions that aggregate instruction counts could miss.

## Risks
- Regex body checks are intentionally brittle and can fail after harmless instruction scheduling or frame-layout refactors.
- Only a few representative functions are pinned, so they do not replace the broader family coverage of the other ABI tests.
- Understanding failures requires interpreting the regex comments as the de facto specification.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gcv_zvfh_zvl4096b -mabi=lp64 -mrvv-vector-bits=scalable -O3 -fno-schedule-insns -fno-schedule-insns2" } */`
- `/* { dg-final { check-function-bodies "**" "" } } */`
