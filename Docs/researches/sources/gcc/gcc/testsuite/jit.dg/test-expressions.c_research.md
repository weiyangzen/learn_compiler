# Research: sources/gcc/gcc/testsuite/jit.dg/test-expressions.c

## Purpose
Make a test function of the form: T test_unary_op (T a) { return OP a; } and return a debug dump of the OP so that the caller can sanity-check the debug dump implementation. It is primarily a positive execution test: the file builds IR, compiles it, resolves symbols, and checks runtime behavior.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_binary_op`, `gcc_jit_block_add_assignment`, `gcc_jit_block_end_with_return`, `gcc_jit_block_end_with_void_return`, `gcc_jit_comparison`, `gcc_jit_context_get_type`, `gcc_jit_context_new_array_access`, `gcc_jit_context_new_array_type`, `gcc_jit_context_new_binary_op`, `gcc_jit_context_new_call`, `gcc_jit_context_new_cast`, `gcc_jit_context_new_comparison`, `gcc_jit_context_new_function`, `gcc_jit_context_new_global`.
- The test also depends on enum/macro selections such as `GCC_JIT_BINARY_OP_BITWISE_AND`, `GCC_JIT_BINARY_OP_BITWISE_OR`, `GCC_JIT_BINARY_OP_BITWISE_XOR`, `GCC_JIT_BINARY_OP_DIVIDE`, `GCC_JIT_BINARY_OP_LOGICAL_AND`, `GCC_JIT_BINARY_OP_LOGICAL_OR`, `GCC_JIT_BINARY_OP_LSHIFT`, `GCC_JIT_BINARY_OP_MINUS`, `GCC_JIT_BINARY_OP_MODULO`, `GCC_JIT_BINARY_OP_MULT`.
- Important data structures in the file are basic blocks, locals, params, array types/accesses, vector types/values that model the source snippet being encoded.

## Control Flow
- `create_code` constructs the JIT IR for the scenario under test.
- `verify_code` resolves generated entry points from the compiled result and executes runtime checks through the harness.
- The IR is staged across multiple basic blocks (8 block creations appear in the source), so control flow shape is part of the behavior being tested.
- Call construction is central to the scenario, so the test exercises libgccjit argument validation in addition to basic IR building.

## Dependencies
- Depends on `libgccjit.h` for all public JIT object types and builder APIs.
- Depends on `harness.h` for the test entry contract plus `CHECK_*`, `note`, and compile/run orchestration.
- Uses external C declarations to model imported symbols that the generated code references or intentionally misuses.

## Integration Points
- Exports named entry points that the harness looks up with `gcc_jit_result_get_code`, so symbol naming is part of the contract.

## Risks
- The test is sensitive to frontend and optimizer behavior because it checks concrete runtime values, symbol visibility, or printed debug strings.
- String-based assertions make the test brittle to wording, formatting, escaping, and pretty-printer precedence changes.
- Vector behavior depends on target support and exact lane/type compatibility rules.

## Test/Build Signals
- Harness assertions are the primary pass/fail signal after IR creation.
- Successful tests usually validate by materializing function pointers from the result and executing them.
