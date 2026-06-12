# Research: sources/gcc/gcc/testsuite/jit.dg/test-compile-to-assembler.c

## Purpose
This file verifies libgccjit’s ability to emit an assembler file for a generated standalone program.

## Important APIs/Data Structures
- Enables `TEST_COMPILING_TO_FILE` with `GCC_JIT_OUTPUT_KIND_ASSEMBLER`.
- Reuses `create-code-for-hello-world-executable.h` to build the generated program.
- Dejagnu checks for file creation and expected output behavior from the assembled-and-linked executable.

## Control Flow
- `create_code` comes from the shared header and generates `hello_world` plus `main`.
- The harness compiles to assembler output.
- External test harness steps assemble/link/run as needed for verification.

## Dependencies
- Depends on `harness.h` and the shared hello-world code generator header.
- Relies on downstream harness helpers that know how to validate assembler output by building an executable.

## Integration Points
- One member of the output-kind family alongside object, executable, and dynamic-library tests.
- Keeps generated program semantics constant while varying only emission format.

## Risks
- Multi-stage verification means failures can come from compile, assemble, link, or run steps.
- Shared code means changes in the helper affect several tests simultaneously.

## Test/Build Signals
- Success means the assembler file exists and can ultimately produce a program printing the expected hello string.
- This is primarily a file-emission pipeline test.
