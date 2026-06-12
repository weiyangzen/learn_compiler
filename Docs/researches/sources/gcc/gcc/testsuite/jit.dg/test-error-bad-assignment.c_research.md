# Research: sources/gcc/gcc/testsuite/jit.dg/test-error-bad-assignment.c

## Purpose
Let's try to inject the equivalent of: void test_fn () { long integer; volatile const void *variable; variable = &integer; long aligned_integer __attribute__((aligned(4))); variable = &aligned_integer; } and verify that the API complains about the mismatching types in the assignments. It is primarily a negative test: success means the API rejects the construction and reports the expected diagnostic.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_block_add_assignment`, `gcc_jit_block_end_with_void_return`, `gcc_jit_context_get_first_error`, `gcc_jit_context_get_last_error`, `gcc_jit_context_get_type`, `gcc_jit_context_new_function`, `gcc_jit_function_new_block`, `gcc_jit_function_new_local`, `gcc_jit_lvalue_get_address`, `gcc_jit_type_get_aligned`, `gcc_jit_type_get_const`, `gcc_jit_type_get_pointer`, `gcc_jit_type_get_volatile`.
- The test also depends on enum/macro selections such as `GCC_JIT_FUNCTION_EXPORTED`, `GCC_JIT_TYPE_LONG`, `GCC_JIT_TYPE_VOID`.
- Important data structures in the file are basic blocks, locals that model the source snippet being encoded.

## Control Flow
- `create_code` constructs the JIT IR for the scenario under test.
- `verify_code` treats compilation failure as the expected outcome and validates the emitted diagnostic text.
- The IR uses explicit basic blocks, even when the scenario is small, so block termination rules remain visible in the test.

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
