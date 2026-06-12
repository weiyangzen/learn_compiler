# Research: sources/gcc/gcc/testsuite/jit.dg/test-debuginfo.c

## Purpose
Essentially this test checks that debug info are generated for globals locals and functions, including type info. The comment below is used as fake code (does not affect the test, use for manual debugging). It is primarily an artifact-validation test: the generated output is later inspected for debugger-visible metadata.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_block_add_assignment`, `gcc_jit_block_end_with_return`, `gcc_jit_context_get_type`, `gcc_jit_context_new_binary_op`, `gcc_jit_context_new_function`, `gcc_jit_context_new_global`, `gcc_jit_context_new_location`, `gcc_jit_context_new_param`, `gcc_jit_context_new_rvalue_from_int`, `gcc_jit_context_set_bool_option`, `gcc_jit_function_new_block`, `gcc_jit_function_new_local`, `gcc_jit_lvalue_as_rvalue`, `gcc_jit_type_get_pointer`.
- The test also depends on enum/macro selections such as `GCC_JIT_BINARY_OP_PLUS`, `GCC_JIT_BOOL_OPTION_DEBUGINFO`, `GCC_JIT_FUNCTION_EXPORTED`, `GCC_JIT_GLOBAL_EXPORTED`, `GCC_JIT_OUTPUT_KIND_EXECUTABLE`, `GCC_JIT_TYPE_CHAR`, `GCC_JIT_TYPE_INT`.
- Important data structures in the file are basic blocks, locals, params that model the source snippet being encoded.

## Control Flow
- `create_code` constructs the JIT IR for the scenario under test.
- The IR uses explicit basic blocks, even when the scenario is small, so block termination rules remain visible in the test.

## Dependencies
- Depends on `libgccjit.h` for all public JIT object types and builder APIs.
- Depends on `harness.h` for the test entry contract plus `CHECK_*`, `note`, and compile/run orchestration.
- Relies on harness compile-to-file mode rather than only in-memory execution.
- The file embeds DejaGnu `dg-final` debug-info checks that integrate with external GDB-based validation.

## Integration Points
- Its output file is consumed by downstream `jit-check-debug-info` directives, so the generated artifact must remain debugger-readable.

## Risks
- The test is sensitive to frontend and optimizer behavior because it checks concrete runtime values, symbol visibility, or printed debug strings.
- Location and debug-info expectations can fail if optimization, file naming, or debugger integration changes.

## Test/Build Signals
- The file opts out of the harness default options, which is itself a build-signal choice to preserve debug-visible constructs.
- Compilation is expected to produce a file artifact rather than only an in-memory result object.
- Embedded `dg-final` directives add post-build checks beyond the C harness callbacks.
