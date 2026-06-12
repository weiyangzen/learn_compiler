# Research: sources/gcc/gcc/testsuite/jit.dg/test-convert-vector.c

## Purpose
Let's try to inject the equivalent of: int __attribute__ ((__vector_size__ (8))) convert_vec(double __attribute__ ((__vector_size__ (16))) double_vec) { return __builtin_convertvector (double_vec, int __attribute__ ((__vector_size__ (8)))); }. It is primarily a positive execution test: the file builds IR, compiles it, resolves symbols, and checks runtime behavior.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_block_add_assignment`, `gcc_jit_block_end_with_return`, `gcc_jit_context_convert_vector`, `gcc_jit_context_get_type`, `gcc_jit_context_new_function`, `gcc_jit_context_new_param`, `gcc_jit_function_new_block`, `gcc_jit_function_new_local`, `gcc_jit_lvalue_as_rvalue`, `gcc_jit_param_as_rvalue`, `gcc_jit_result_get_code`, `gcc_jit_type_get_vector`.
- The test also depends on enum/macro selections such as `GCC_JIT_FUNCTION_EXPORTED`, `GCC_JIT_TYPE_DOUBLE`, `GCC_JIT_TYPE_INT`.
- Important data structures in the file are basic blocks, locals, params, vector types/values that model the source snippet being encoded.

## Control Flow
- `create_code` constructs the JIT IR for the scenario under test.
- `verify_code` resolves generated entry points from the compiled result and executes runtime checks through the harness.
- The IR uses explicit basic blocks, even when the scenario is small, so block termination rules remain visible in the test.

## Dependencies
- Depends on `libgccjit.h` for all public JIT object types and builder APIs.
- Depends on `harness.h` for the test entry contract plus `CHECK_*`, `note`, and compile/run orchestration.

## Integration Points
- Exports named entry points that the harness looks up with `gcc_jit_result_get_code`, so symbol naming is part of the contract.

## Risks
- The test is sensitive to frontend and optimizer behavior because it checks concrete runtime values, symbol visibility, or printed debug strings.
- Vector behavior depends on target support and exact lane/type compatibility rules.

## Test/Build Signals
- Harness assertions are the primary pass/fail signal after IR creation.
- Successful tests usually validate by materializing function pointers from the result and executing them.
