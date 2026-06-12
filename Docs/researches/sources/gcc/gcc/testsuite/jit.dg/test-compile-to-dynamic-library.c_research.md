# Research: sources/gcc/gcc/testsuite/jit.dg/test-compile-to-dynamic-library.c

## Purpose
This testcase verifies libgccjit output to a dynamic library, generating an exported `hello_world` function rather than a full executable.

## Important APIs/Data Structures
- Uses `TEST_COMPILING_TO_FILE` with `GCC_JIT_OUTPUT_KIND_DYNAMIC_LIBRARY`.
- Builds imported `printf` and exported `hello_world(const char *name)` directly in the file.
- Inserts a comment into the generated block and emits a straightforward call to `printf`.
- Dejagnu checks both file creation and behavior through a separate verifier executable.

## Control Flow
- `create_code` builds the exported function body that prints `hello from %s
`.
- The harness compiles to a `.so` file.
- The external harness loads the library or links a verifier executable to confirm the exported function works.

## Dependencies
- Depends on libgccjit compile-to-file support, the C library’s `printf`, and `harness.h`.
- Separate from the shared hello-world header because no `main` should be emitted into the library.

## Integration Points
- Covers a different artifact kind from the executable/object/assembler family while preserving the same user-visible output.
- Important for embedders that want JIT-produced shared objects.

## Risks
- Dynamic library loading and symbol visibility are platform-sensitive.
- Verification depends on out-of-band harness logic, so failures may span generation and dynamic loading paths.

## Test/Build Signals
- Success means the `.so` file is created and the verifier observes the expected printed string.
- This is an artifact-generation and exported-symbol test rather than an in-process JIT execution test.
