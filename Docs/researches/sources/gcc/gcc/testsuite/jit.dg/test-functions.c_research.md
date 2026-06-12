# Research: sources/gcc/gcc/testsuite/jit.dg/test-functions.c

## Purpose
Let's try to inject the equivalent of: static double hidden_mult (double a, double b) { return x * x; } double my_square (double x) { return my_mult (x, x); } where hidden_mult can potentially be inline __attribute__((always_inline)). It is primarily a positive execution test: the file builds IR, compiles it, resolves symbols, and checks runtime behavior.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_block_add_assignment`, `gcc_jit_block_end_with_return`, `gcc_jit_block_end_with_void_return`, `gcc_jit_context_enable_dump`, `gcc_jit_context_get_builtin_function`, `gcc_jit_context_get_type`, `gcc_jit_context_new_binary_op`, `gcc_jit_context_new_call`, `gcc_jit_context_new_function`, `gcc_jit_context_new_param`, `gcc_jit_context_new_rvalue_from_int`, `gcc_jit_context_one`, `gcc_jit_function_as_object`, `gcc_jit_function_kind`.
- The test also depends on enum/macro selections such as `GCC_JIT_BINARY_OP_MULT`, `GCC_JIT_FUNCTION_ALWAYS_INLINE`, `GCC_JIT_FUNCTION_EXPORTED`, `GCC_JIT_FUNCTION_INTERNAL`, `GCC_JIT_TYPE_CONST_CHAR_PTR`, `GCC_JIT_TYPE_DOUBLE`, `GCC_JIT_TYPE_INT`, `GCC_JIT_TYPE_VOID`.
- Important data structures in the file are basic blocks, params that model the source snippet being encoded.

## Control Flow
- `create_code` constructs the JIT IR for the scenario under test.
- `verify_code` resolves generated entry points from the compiled result and executes runtime checks through the harness.
- The IR is staged across multiple basic blocks (5 block creations appear in the source), so control flow shape is part of the behavior being tested.
- Call construction is central to the scenario, so the test exercises libgccjit argument validation in addition to basic IR building.

## Dependencies
- Depends on `libgccjit.h` for all public JIT object types and builder APIs.
- Depends on `harness.h` for the test entry contract plus `CHECK_*`, `note`, and compile/run orchestration.

## Integration Points
- Exports named entry points that the harness looks up with `gcc_jit_result_get_code`, so symbol naming is part of the contract.
- Touches diagnostic dump plumbing, so it doubles as coverage for libgccjit debug-output integration.
- Exercises builtin-function lookup, which bridges libgccjit surface APIs to GCC builtin catalogs and target support.

## Risks
- The test is sensitive to frontend and optimizer behavior because it checks concrete runtime values, symbol visibility, or printed debug strings.
- String-based assertions make the test brittle to wording, formatting, escaping, and pretty-printer precedence changes.

## Test/Build Signals
- Harness assertions are the primary pass/fail signal after IR creation.
- Successful tests usually validate by materializing function pointers from the result and executing them.
