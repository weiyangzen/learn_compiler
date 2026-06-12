# Research: sources/gcc/gcc/testsuite/jit.dg/test-add-driver-options.c

## Purpose
This runtime libgccjit test verifies that extra driver options added to the context influence final linking, allowing JIT-generated code to call a symbol from an external test library.

## Important APIs/Data Structures
- Compile-time guard `LIBGCCJIT_HAVE_gcc_jit_context_add_driver_option`.
- Calls `gcc_jit_context_add_driver_option(ctxt, "-L./")` and `...("-ladd-driver-options-testlib")`.
- Generates exported `caller_function` and imported `callee_function`.
- `verify_code` resolves `callee_function` from the result and expects return value `1978`.

## Control Flow
- `create_code` augments the link driver flags, creates an imported callee declaration, and emits a caller that returns the callee’s result.
- The harness compiles the JIT context normally.
- `verify_code` fetches the symbol from the result and calls it to ensure the external library was linked in.

## Dependencies
- Depends on libgccjit driver-option support and companion library source `add-driver-options-testlib.c`.
- Uses `harness.h` runtime execution path.

## Integration Points
- Validates the interaction between high-level JIT IR and low-level linker command-line construction.
- Particularly important for embedders that need custom library search paths.

## Risks
- The test assumes the companion library has already been built and is discoverable in `./`.
- Environment or linker changes can cause failures unrelated to IR correctness.

## Test/Build Signals
- Runtime pass requires successful compilation, linking with added options, symbol resolution, and the expected constant return.
- The preprocessor guard also acts as an API-availability signal.
