# Research: sources/gcc/gcc/testsuite/jit.dg/test-compile-to-object.c

## Purpose
This testcase verifies object-file output mode for libgccjit by generating the same hello-world program used in the other compile-to-file tests.

## Important APIs/Data Structures
- `TEST_COMPILING_TO_FILE` with `GCC_JIT_OUTPUT_KIND_OBJECT_FILE`.
- Reuses `create-code-for-hello-world-executable.h`.
- Dejagnu checks that the object file exists and can be linked into a runnable executable that prints the expected output.

## Control Flow
- Shared `create_code` builds the program IR.
- The harness writes an object file.
- External harness steps link and run a derived executable for validation.

## Dependencies
- Depends on libgccjit object emission, `harness.h`, and the shared hello-world code generator.
- Requires a linker step in the surrounding test harness.

## Integration Points
- Tests a middle artifact format between direct executable emission and assembler emission.
- Keeps program semantics fixed so only file-kind behavior varies.

## Risks
- Object-file verification spans multiple toolchain stages, so failures can come after JIT generation.
- Shared-code coupling mirrors the other compile-to-file tests.

## Test/Build Signals
- Success means the object file exists and can ultimately produce a runnable program with the expected output string.
- This is an artifact-pipeline validation test, not an in-process execution test.
