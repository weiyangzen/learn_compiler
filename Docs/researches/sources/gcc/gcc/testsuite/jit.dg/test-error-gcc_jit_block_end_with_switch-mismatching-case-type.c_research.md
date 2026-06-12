# Research: sources/gcc/gcc/testsuite/jit.dg/test-error-gcc_jit_block_end_with_switch-mismatching-case-type.c

## Purpose
Let's try to inject the equivalent of: int test_switch (int x) { switch (x) { case (long long)0 ... (long long)5: return 3; default: return 10; } } and verify that the floating-point case is an error. It is primarily a negative test: success means the API rejects the construction and reports the expected diagnostic.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_block_end_with_return`, `gcc_jit_block_end_with_switch`, `gcc_jit_case`, `gcc_jit_context_get_first_error`, `gcc_jit_context_get_type`, `gcc_jit_context_new_case`, `gcc_jit_context_new_function`, `gcc_jit_context_new_param`, `gcc_jit_context_new_rvalue_from_int`, `gcc_jit_function_new_block`, `gcc_jit_param_as_rvalue`.
- The test also depends on enum/macro selections such as `GCC_JIT_FUNCTION_EXPORTED`, `GCC_JIT_TYPE_INT`, `GCC_JIT_TYPE_LONG_LONG`.
- Important data structures in the file are basic blocks, params that model the source snippet being encoded.

## Control Flow
- `create_code` constructs the JIT IR for the scenario under test.
- `verify_code` treats compilation failure as the expected outcome and validates the emitted diagnostic text.
- The IR is staged across multiple basic blocks (3 block creations appear in the source), so control flow shape is part of the behavior being tested.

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
