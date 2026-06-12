# Research: sources/gcc/gcc/testsuite/jit.dg/test-temp.c
## Purpose
Checks support for unnamed temporaries created with `gcc_jit_function_new_temp` and ensures their synthesized names do not leak into assembler output.

## Important APIs/Data Structures
Uses exported function `func`, a temp lvalue allocated via `gcc_jit_function_new_temp`, and compile-to-assembler harness mode.

## Control Flow
`create_code` emits `func()` that creates a temp, assigns constant `10` to it, and returns it. `verify_code` only checks that compilation succeeded; output scanning is done by dejagnu.

## Dependencies
Depends on `libgccjit.h` and `harness.h`.

## Integration Points
This is a naming and temporary-storage test more than a semantic one.

## Risks
Temporary variables often receive internal synthetic names, and the test specifically guards against those implementation details leaking into emitted assembly text.

## Test/Build Signals
The assembler file must exist and must not contain the string `JITTMP`.
