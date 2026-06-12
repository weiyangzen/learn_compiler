# Research: sources/gcc/gcc/testsuite/jit.dg/test-string-literal.c
## Purpose
Validates basic string-literal creation and return from generated code.

## Important APIs/Data Structures
Uses `gcc_jit_context_new_string_literal`, `GCC_JIT_TYPE_CONST_CHAR_PTR`, and a single exported function `test_string_literal`.

## Control Flow
`create_code` builds a function returning the literal `"hello world"`. `verify_code` resolves the symbol, calls it, checks the pointer is non-null, and compares the returned string with `strcmp`.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and `string.h`.

## Integration Points
This is the simplest constant-string emission test and acts as a baseline for more complex literal coverage.

## Risks
Literal lowering bugs, section-placement problems, or incorrect null termination would be caught here.

## Test/Build Signals
The runtime signal is a successful exact string comparison against `"hello world"`.
