# Research: sources/gcc/gcc/testsuite/jit.dg/test-error-array-bounds.c

## Purpose
Let's try to inject the equivalent of: char test_array_bounds (void) { char buffer[10]; return buffer[10]; } with -Warray-bounds and -ftree-vrp and verify that the out-of-bounds access is detected and reported as a jit error. It is primarily a negative test: success means the API rejects the construction and reports the expected diagnostic.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_block_end_with_return`, `gcc_jit_context_add_command_line_option`, `gcc_jit_context_get_last_error`, `gcc_jit_context_get_type`, `gcc_jit_context_new_array_access`, `gcc_jit_context_new_array_type`, `gcc_jit_context_new_function`, `gcc_jit_context_new_location`, `gcc_jit_context_new_rvalue_from_int`, `gcc_jit_function_new_block`, `gcc_jit_function_new_local`, `gcc_jit_lvalue_as_rvalue`.
- The test also depends on enum/macro selections such as `GCC_JIT_FUNCTION_EXPORTED`, `GCC_JIT_TYPE_CHAR`, `GCC_JIT_TYPE_INT`.
- Important data structures in the file are basic blocks, locals, array types/accesses that model the source snippet being encoded.

## Control Flow
- `create_code` constructs the JIT IR for the scenario under test.
- `verify_code` treats compilation failure as the expected outcome and validates the emitted diagnostic text.
- The IR uses explicit basic blocks, even when the scenario is small, so block termination rules remain visible in the test.

## Dependencies
- Depends on `libgccjit.h` for all public JIT object types and builder APIs.
- Depends on `harness.h` for the test entry contract plus `CHECK_*`, `note`, and compile/run orchestration.

## Integration Points
- Integrates with GCC driver/backend flags to make a specific optimization, warning, or GC path observable.

## Risks
- This is a negative test, so over-broad diagnostic wording changes or shifts in validation timing can break it even when the underlying guard still exists.
- String-based assertions make the test brittle to wording, formatting, escaping, and pretty-printer precedence changes.
- Extra driver options can make the result target- and toolchain-sensitive rather than purely API-sensitive.
- Location and debug-info expectations can fail if optimization, file naming, or debugger integration changes.

## Test/Build Signals
- Error text retrieved from the context is an explicit expected signal, not just an incidental log.
- The test adds explicit GCC options: `-Warray-bounds`, `-ftree-vrp`, `-fdiagnostics-color=never`, `-fdiagnostics-urls=never`.
