# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/strlen-7.c

## Purpose
This testcase exercises string or memory builtin folding and libc semantic preservation within GCC's `gcc.c-torture/execute` harness. It belongs to the `strlen` testcase family and is intended to execute successfully after compilation, using runtime behavior rather than compile-only diagnostics as the final oracle. The source provides a `main` entry point that drives the reduced scenario and turns any regression into an abnormal termination or mismatched observable result. An inline comment records the motivating context: Test to verify that a strlen() call with a pointer to a dynamic type doesn't make assumptions based on the static type of the original pointer. See g++.dg/init/strlen.C for the corresponding C++ test..

## Important APIs/Data Structures
- Function definitions under test: init, test_dynamic_type, main.
- Struct types present in the testcase: A, B.
- Compiler builtins referenced directly: __builtin_offsetof, __builtin_strcpy, __builtin_memcpy, __builtin_strlen, __builtin_abort, __builtin_malloc.

## Control Flow
Execution flows through init, test_dynamic_type, main. The control shape is compact but non-trivial, containing 1 conditional checks, 1 `for` loops. Failure paths terminate via `abort` or `__builtin_abort`, making the runtime oracle explicit and easy for the testsuite to observe.

## Dependencies
- Header dependencies: none; the testcase relies on builtin types or explicit `extern` declarations.
- Library or runtime calls observed in the source: strlen.
- GCC builtin dependencies: __builtin_offsetof, __builtin_strcpy, __builtin_memcpy, __builtin_strlen, __builtin_abort, __builtin_malloc.

## Integration Points
The file integrates with the GCC testsuite through the `gcc.c-torture/execute` convention: compile the testcase, run the produced binary, and treat abnormal termination or mismatched output as failure. `main` is the concrete handoff point between generated code and the harness, because it encapsulates the scenario and emits the final pass/fail signal. The source path `sources/gcc/gcc/testsuite/gcc.c-torture/execute/strlen-7.c` is itself an integration point because GCC's regression infrastructure groups and schedules it by directory semantics and filename identity.

## Risks
Direct builtin usage means backend, middle-end, and target hook changes can alter semantics even when the surrounding C source looks stable. String and memory cases are vulnerable to miscompilations in builtin folding, alias reasoning, or object-size inference where optimized calls differ from their library semantics.

## Test/Build Signals
No unusual DejaGnu metadata is present, so the default `gcc.c-torture/execute` compile-and-run flow is the primary build signal. A standalone `main` function confirms the file is self-checking at runtime and does not depend on an external driver. `abort`-based assertions provide the dominant pass/fail signal.
