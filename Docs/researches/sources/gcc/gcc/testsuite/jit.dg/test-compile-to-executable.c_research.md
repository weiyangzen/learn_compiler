# Research: sources/gcc/gcc/testsuite/jit.dg/test-compile-to-executable.c

## Purpose
This testcase checks libgccjit’s direct executable output mode by generating a small hello-world-style program.

## Important APIs/Data Structures
- `TEST_COMPILING_TO_FILE` with `GCC_JIT_OUTPUT_KIND_EXECUTABLE`.
- Reuses `create-code-for-hello-world-executable.h` for IR construction.
- Dejagnu verifies file creation and execution output.

## Control Flow
- Shared `create_code` builds `hello_world` and exported `main`.
- The harness compiles straight to an executable file.
- The testsuite runs the emitted binary and checks its stdout.

## Dependencies
- Depends on libgccjit executable emission, `harness.h`, and the shared hello-world generator.
- Also depends on host ability to run the produced executable.

## Integration Points
- Canonical smoke test for compile-to-executable mode.
- Shares semantics with assembler/object tests so differences isolate output-mode behavior.

## Risks
- Platform execution permissions or loader differences can affect the result.
- Shared helper changes impact multiple output-kind tests at once.

## Test/Build Signals
- The expected signal is an executable file that runs and prints `hello from ./output-of-test-compile-to-executable.c.exe`.
- This is a compile-to-file plus runtime artifact validation test.
