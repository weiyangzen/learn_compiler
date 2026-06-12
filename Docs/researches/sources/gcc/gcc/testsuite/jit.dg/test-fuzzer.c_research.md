# Research: sources/gcc/gcc/testsuite/jit.dg/test-fuzzer.c

## Purpose
Fuzz-testing of libgccjit API. Currently this triggers internal compiler errors, typically due to type mismatches. It is primarily an API-behavior test driven through the common JIT harness.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_binary_op`, `gcc_jit_block_add_assignment`, `gcc_jit_block_add_eval`, `gcc_jit_block_end_with_return`, `gcc_jit_context_get_type`, `gcc_jit_context_new_binary_op`, `gcc_jit_context_new_field`, `gcc_jit_context_new_function`, `gcc_jit_context_new_global`, `gcc_jit_context_new_location`, `gcc_jit_context_new_param`, `gcc_jit_context_new_rvalue_from_double`, `gcc_jit_context_new_rvalue_from_int`, `gcc_jit_context_new_string_literal`.
- The test also depends on enum/macro selections such as `GCC_JIT_BINARY_OP_LOGICAL_OR`, `GCC_JIT_FUNCTION_IMPORTED`, `GCC_JIT_GLOBAL_EXPORTED`, `GCC_JIT_TYPE_CHAR`, `GCC_JIT_TYPE_CONST_CHAR_PTR`, `GCC_JIT_TYPE_DOUBLE`, `GCC_JIT_TYPE_FILE_PTR`, `GCC_JIT_TYPE_FLOAT`, `GCC_JIT_TYPE_INT`, `GCC_JIT_TYPE_LONG`.
- Important data structures in the file are basic blocks, locals, params, struct/field metadata, vector types/values that model the source snippet being encoded.

## Control Flow
- `create_code` constructs the JIT IR for the scenario under test.
- `verify_code` only checks the high-level compile outcome expected by the harness.
- The IR uses explicit basic blocks, even when the scenario is small, so block termination rules remain visible in the test.

## Dependencies
- Depends on `libgccjit.h` for all public JIT object types and builder APIs.
- Depends on `harness.h` for the test entry contract plus `CHECK_*`, `note`, and compile/run orchestration.

## Integration Points
- Integrates with the testsuite by exposing exactly the entry points and diagnostics that the common harness expects.

## Risks
- The test is sensitive to frontend and optimizer behavior because it checks concrete runtime values, symbol visibility, or printed debug strings.
- Location and debug-info expectations can fail if optimization, file naming, or debugger integration changes.
- Vector behavior depends on target support and exact lane/type compatibility rules.

## Test/Build Signals
- The file relies on the default testsuite compile/verify cycle established by `harness.h`.
