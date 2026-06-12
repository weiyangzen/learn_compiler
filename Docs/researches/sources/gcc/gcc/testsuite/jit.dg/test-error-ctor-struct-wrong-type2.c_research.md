# Research: sources/gcc/gcc/testsuite/jit.dg/test-error-ctor-struct-wrong-type2.c

## Purpose
Test that the proper error is triggered when we build a ctor for an struct type, but has the type wrong on a field. Like test-error-ctor-struct-wrong-type.c, but with implicit fields. It is primarily a negative test: success means the API rejects the construction and reports the expected diagnostic.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_context_get_first_error`, `gcc_jit_context_get_last_error`, `gcc_jit_context_get_type`, `gcc_jit_context_new_field`, `gcc_jit_context_new_rvalue_from_double`, `gcc_jit_context_new_struct_constructor`, `gcc_jit_context_new_struct_type`, `gcc_jit_struct_as_type`.
- The test also depends on enum/macro selections such as `GCC_JIT_TYPE_FLOAT`, `GCC_JIT_TYPE_INT`.
- Important data structures in the file are struct/field metadata that model the source snippet being encoded.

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
