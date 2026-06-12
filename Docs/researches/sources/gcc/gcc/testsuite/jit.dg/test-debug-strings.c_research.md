# Research: sources/gcc/gcc/testsuite/jit.dg/test-debug-strings.c

## Purpose
Build various compound expressions, and verify that they have sane debug strings. It is primarily an API-behavior test driven through the common JIT harness.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_context_get_type`, `gcc_jit_context_new_binary_op`, `gcc_jit_context_new_cast`, `gcc_jit_context_new_comparison`, `gcc_jit_context_new_field`, `gcc_jit_context_new_function`, `gcc_jit_context_new_opaque_struct`, `gcc_jit_context_new_string_literal`, `gcc_jit_function_new_local`, `gcc_jit_lvalue_as_object`, `gcc_jit_lvalue_as_rvalue`, `gcc_jit_object_get_debug_string`, `gcc_jit_rvalue_as_object`, `gcc_jit_rvalue_dereference_field`.
- The test also depends on enum/macro selections such as `GCC_JIT_BINARY_OP_`, `GCC_JIT_COMPARISON_`, `GCC_JIT_FUNCTION_EXPORTED`, `GCC_JIT_TYPE_INT`, `GCC_JIT_TYPE_VOID`.
- Important data structures in the file are locals, struct/field metadata that model the source snippet being encoded.

## Control Flow
- `create_code` constructs the JIT IR for the scenario under test.
- `verify_code` only checks the high-level compile outcome expected by the harness.

## Dependencies
- Depends on `libgccjit.h` for all public JIT object types and builder APIs.
- Depends on `harness.h` for the test entry contract plus `CHECK_*`, `note`, and compile/run orchestration.

## Integration Points
- Integrates with the testsuite by exposing exactly the entry points and diagnostics that the common harness expects.

## Risks
- The test is sensitive to frontend and optimizer behavior because it checks concrete runtime values, symbol visibility, or printed debug strings.
- String-based assertions make the test brittle to wording, formatting, escaping, and pretty-printer precedence changes.

## Test/Build Signals
- Harness assertions are the primary pass/fail signal after IR creation.
