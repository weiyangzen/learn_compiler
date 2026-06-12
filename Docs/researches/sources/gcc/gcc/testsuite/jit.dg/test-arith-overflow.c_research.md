# Research: sources/gcc/gcc/testsuite/jit.dg/test-arith-overflow.c

## Purpose
This runtime testcase validates libgccjit access to GCC overflow builtins for signed and unsigned arithmetic. It checks both the computed result and the overflow flag across add, subtract, and multiply.

## Important APIs/Data Structures
- Helper `create_overflow_fn` parameterized by operand type, function name, and builtin name.
- Builtins retrieved with `gcc_jit_context_get_builtin_function`, e.g. `__builtin_add_overflow`.
- Generated functions return the arithmetic result and write the overflow bit through a `bool *ovf` out parameter.
- Verification helpers cover signed `int` and `unsigned int` cases with edge values like `INT_MAX`, `INT_MIN`, and `UINT_MAX`.

## Control Flow
- `create_code` emits six functions: add/sub/mul for signed and unsigned ints.
- Each generated function creates a local `result`, calls the builtin with `&result`, stores the builtin’s boolean return into `*ovf`, and returns `result`.
- `verify_code` calls each function with normal and overflow-inducing inputs and checks both outputs.

## Dependencies
- Depends on libgccjit builtin-function lookup and `harness.h`.
- Uses C headers for limit constants and `bool`.

## Integration Points
- Validates a high-value interop path: JIT IR invoking GCC builtins with by-reference result passing.
- Useful for embedders implementing checked arithmetic or sanitizer-like logic.

## Risks
- Builtin signatures are described in comments as variadic in metadata even though semantically fixed, so incorrect API handling here could be subtle.
- Overflow behavior must match GCC builtin semantics exactly, including wraparound results.

## Test/Build Signals
- Runtime assertions on both result and overflow bit are the signal.
- Coverage of normal and edge cases makes this stronger than a single smoke test.
