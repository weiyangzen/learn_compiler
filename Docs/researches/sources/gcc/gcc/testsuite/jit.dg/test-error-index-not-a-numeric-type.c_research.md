# Research: sources/gcc/gcc/testsuite/jit.dg/test-error-index-not-a-numeric-type.c

## Purpose
Let's try to access an array at an index that isn't of a numeric type and verify that the API complains about the bad type. It is primarily a negative test: success means the API rejects the construction and reports the expected diagnostic.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_context_get_first_error`, `gcc_jit_context_new_array_access`, `gcc_jit_context_new_string_literal`.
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
