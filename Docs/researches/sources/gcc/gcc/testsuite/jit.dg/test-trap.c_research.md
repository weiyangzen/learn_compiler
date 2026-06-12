# Research: sources/gcc/gcc/testsuite/jit.dg/test-trap.c
## Purpose
Ensures libgccjit can build code containing an obvious invalid memory write without the test harness attempting to execute it.

## Important APIs/Data Structures
Uses `gcc_jit_context_new_rvalue_from_ptr` to form a null `int *`, `gcc_jit_rvalue_dereference` to create the lvalue, and a single exported function `test_trap`.

## Control Flow
`create_code` emits `test_trap()` that stores `42` through a null pointer and then returns void. `verify_code` resolves the function pointer but deliberately does not call it.

## Dependencies
Depends on `libgccjit.h` and `harness.h`.

## Integration Points
This is a construction-path test for unsafe IR, ensuring the API can represent the code even though executing it would fault.

## Risks
The test intentionally avoids semantic execution, so its coverage is limited to IR construction and symbol resolution. Still, such code paths are useful for compiler robustness.

## Test/Build Signals
The signal is successful compilation and non-null lookup of `test_trap`, with no execution attempt.
