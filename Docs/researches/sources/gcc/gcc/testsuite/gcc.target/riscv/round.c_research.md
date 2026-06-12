# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/round.c

## Purpose
Validates rounding builtin expansion and, for the wrapper case, that RISC-V emits direct conversion instructions instead of libcalls for supported rounding modes.

## Important APIs/Data Structures
Key symbols: main, NEQ, DECL_FUNC, DECL_ALL_ROUNDS_FOR, TEST_ROUND.

## Control Flow
the code uses explicit abort paths to signal semantic regressions; macro expansion manufactures the repetitive typed test variants rather than handwritten copies; primary entry points in this file are main.

## Dependencies
- local/system includes: math.h.
- externally provided functions/types referenced from this TU: abort, exit.

## Integration Points
- reuses neighboring testsuite helpers: math.h.

## Risks
- the reduced reproducer is intentionally narrow, so unrelated backend heuristic shifts can still affect the expected code shape.

## Test/Build Signals
- validation is compile success under the listed target options
