# Research: sources/gcc/gcc/testsuite/jit.dg/test-error-impossible-must-tail-call.c

## Purpose
Let's try to inject the equivalent of: int test (int i) { return [MUST TAIL CALL] returns_struct (i).i; } and verify that we get a sane error when the tail call optimization can't be done. It is primarily a negative test: success means the API rejects the construction and reports the expected diagnostic.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_block_end_with_return`, `gcc_jit_context_get_first_error`, `gcc_jit_context_get_type`, `gcc_jit_context_new_array_type`, `gcc_jit_context_new_call`, `gcc_jit_context_new_field`, `gcc_jit_context_new_function`, `gcc_jit_context_new_param`, `gcc_jit_context_new_struct_type`, `gcc_jit_function_new_block`, `gcc_jit_param_as_rvalue`, `gcc_jit_rvalue_access_field`, `gcc_jit_rvalue_set_bool_require_tail_call`, `gcc_jit_struct_as_type`.
- The test also depends on enum/macro selections such as `GCC_JIT_FUNCTION_EXPORTED`, `GCC_JIT_FUNCTION_IMPORTED`, `GCC_JIT_TYPE_CHAR`, `GCC_JIT_TYPE_INT`.
- Important data structures in the file are basic blocks, params, struct/field metadata, array types/accesses that model the source snippet being encoded.

## Control Flow
- `create_code` constructs the JIT IR for the scenario under test.
- `verify_code` treats compilation failure as the expected outcome and validates the emitted diagnostic text.
- The IR uses explicit basic blocks, even when the scenario is small, so block termination rules remain visible in the test.
- Call construction is central to the scenario, so the test exercises libgccjit argument validation in addition to basic IR building.

## Dependencies
- Depends on `libgccjit.h` for all public JIT object types and builder APIs.
- Depends on `harness.h` for the test entry contract plus `CHECK_*`, `note`, and compile/run orchestration.
- Uses external C declarations to model imported symbols that the generated code references or intentionally misuses.

## Integration Points
- Integrates with the testsuite by exposing exactly the entry points and diagnostics that the common harness expects.

## Risks
- This is a negative test, so over-broad diagnostic wording changes or shifts in validation timing can break it even when the underlying guard still exists.
- String-based assertions make the test brittle to wording, formatting, escaping, and pretty-printer precedence changes.
- Tail-call requirements are backend-sensitive and can fail for ABI or code-generation reasons beyond the source-level intent.

## Test/Build Signals
- Harness assertions are the primary pass/fail signal after IR creation.
- Error text retrieved from the context is an explicit expected signal, not just an incidental log.
