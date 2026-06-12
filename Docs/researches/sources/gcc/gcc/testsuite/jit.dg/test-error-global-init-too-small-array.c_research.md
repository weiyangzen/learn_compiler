# Research: sources/gcc/gcc/testsuite/jit.dg/test-error-global-init-too-small-array.c

## Purpose
Test that the proper error is triggered when we initialize a global array with a ctor with too many values. Using gcc_jit_global_set_initializer_rvalue(). It is primarily a negative test: success means the API rejects the construction and reports the expected diagnostic.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_context_get_first_error`, `gcc_jit_context_get_last_error`, `gcc_jit_context_get_type`, `gcc_jit_context_new_array_constructor`, `gcc_jit_context_new_array_type`, `gcc_jit_context_new_global`, `gcc_jit_context_new_rvalue_from_int`, `gcc_jit_global_set_initializer_rvalue`.
- The test also depends on enum/macro selections such as `GCC_JIT_GLOBAL_EXPORTED`, `GCC_JIT_TYPE_FLOAT`.
- Important data structures in the file are array types/accesses that model the source snippet being encoded.

## Control Flow
- `create_code` constructs the JIT IR for the scenario under test.
- `verify_code` treats compilation failure as the expected outcome and validates the emitted diagnostic text.

## Dependencies
- Depends on `libgccjit.h` for all public JIT object types and builder APIs.
- Depends on `harness.h` for the test entry contract plus `CHECK_*`, `note`, and compile/run orchestration.

## Integration Points
- Integrates with the testsuite by exposing exactly the entry points and diagnostics that the common harness expects.

## Risks
- This is a negative test, so over-broad diagnostic wording changes or shifts in validation timing can break it even when the underlying guard still exists.
- String-based assertions make the test brittle to wording, formatting, escaping, and pretty-printer precedence changes.

## Test/Build Signals
- Harness assertions are the primary pass/fail signal after IR creation.
- Error text retrieved from the context is an explicit expected signal, not just an incidental log.
