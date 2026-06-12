# Research: sources/gcc/gcc/testsuite/jit.dg/create-code-for-hello-world-executable.h

## Purpose
This shared header factors out libgccjit IR construction for tests that emit a standalone executable or linkable artifact printing `hello from %s`. It avoids duplicating the same IR-building logic across compile-to-file tests.

## Important APIs/Data Structures
- Defines `create_code (gcc_jit_context *ctxt, void *user_data)`.
- Builds imported `printf`, internal helper `hello_world`, and exported `main`.
- Uses libgccjit object constructors such as `gcc_jit_context_new_function`, `gcc_jit_context_new_param`, `gcc_jit_context_new_string_literal`, `gcc_jit_context_new_call`, and `gcc_jit_context_new_array_access`.
- Constructs pointer types for `char **argv` and casts `argv[0]` to `const char *` before passing it to `hello_world`.

## Control Flow
- First creates a helper function that emits `printf("hello from %s
", name)`.
- Then creates `main(argc, argv)`, loads `argv[0]`, calls `hello_world`, and returns zero.
- The generated control flow is straight-line: one block per function.

## Dependencies
- Depends on libgccjit C API types and builders.
- Included by compile-to-assembler, compile-to-executable, and compile-to-object tests; the dynamic-library case reimplements a subset because it has no `main`.

## Integration Points
- Shared by multiple `TEST_COMPILING_TO_FILE` testcases to keep the emitted program behavior identical while varying output kind.
- The generated string output is the verification contract for downstream harness checks.

## Risks
- Header defines a non-static function body, so it must only be included in contexts designed around that pattern.
- Any change to the generated program text affects multiple tests simultaneously.
- The code assumes a C-style `argv[0]` is available and printable.

## Test/Build Signals
- Success is not this header compiling alone; success is the downstream tests producing file artifacts whose execution prints the expected hello string.
- Shared use across output-kind tests makes it a high-leverage support component.
