# Research: sources/gcc/gcc/testsuite/jit.dg/test-error-target-info.c

## Purpose
Verify that the correct error message was emitted. It is primarily a negative test: success means the API rejects the construction and reports the expected diagnostic.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_context_acquire`, `gcc_jit_context_compile`, `gcc_jit_context_get_last_error`, `gcc_jit_context_get_target_info`, `gcc_jit_context_release`, `gcc_jit_target_info`, `gcc_jit_target_info_release`.

## Control Flow
- `create_code` constructs the JIT IR for the scenario under test.
- `verify_code` treats compilation failure as the expected outcome and validates the emitted diagnostic text.

## Dependencies
- Depends on `libgccjit.h` for all public JIT object types and builder APIs.
- Depends on `harness.h` for the test entry contract plus `CHECK_*`, `note`, and compile/run orchestration.

## Integration Points
- Interacts directly with context compilation APIs instead of relying only on the default harness compile wrapper.
- Touches target introspection APIs, tying the test to target-dependent backend metadata.

## Risks
- This is a negative test, so over-broad diagnostic wording changes or shifts in validation timing can break it even when the underlying guard still exists.
- String-based assertions make the test brittle to wording, formatting, escaping, and pretty-printer precedence changes.

## Test/Build Signals
- Error text retrieved from the context is an explicit expected signal, not just an incidental log.
