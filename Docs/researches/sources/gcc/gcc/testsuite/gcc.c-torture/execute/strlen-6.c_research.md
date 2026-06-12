# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/strlen-6.c

## Purpose
This testcase exercises formatted output expansion and libc-call result accounting within GCC's `gcc.c-torture/execute` harness. It belongs to the `strlen` testcase family and is intended to execute successfully after compilation, using runtime behavior rather than compile-only diagnostics as the final oracle. The source provides a `main` entry point that drives the reduced scenario and turns any regression into an abnormal termination or mismatched observable result. An inline comment records the motivating context: Test to verify that strlen() calls with conditional expressions and unterminated arrays or pointers to such things as arguments are evaluated without making assumptions about array sizes..

## Important APIs/Data Structures
- Function definitions under test: test_binary_cond_expr_global, test_binary_cond_expr_local, test_ternary_cond_expr, test_binary_cond_expr_arrayptr, main.
- Declared external or helper interfaces: strlen.
- Preprocessor fixtures: A.
- File-scope objects that carry state across helper calls: nfails, i0, ca, cb, va, vb.
- Compiler builtins referenced directly: __builtin_printf, __builtin_abort.

## Control Flow
Execution flows through test_binary_cond_expr_global, test_binary_cond_expr_local, test_ternary_cond_expr, test_binary_cond_expr_arrayptr, main. The control shape is compact but non-trivial, containing 1 conditional checks, 1 `for` loops, 1 `while` loops. Failure paths terminate via `abort` or `__builtin_abort`, making the runtime oracle explicit and easy for the testsuite to observe.

## Dependencies
- Header dependencies: none; the testcase relies on builtin types or explicit `extern` declarations.
- Library or runtime calls observed in the source: strlen.
- GCC builtin dependencies: __builtin_printf, __builtin_abort.

## Integration Points
The file integrates with the GCC testsuite through the `gcc.c-torture/execute` convention: compile the testcase, run the produced binary, and treat abnormal termination or mismatched output as failure. `main` is the concrete handoff point between generated code and the harness, because it encapsulates the scenario and emits the final pass/fail signal. Observable output is part of the integration contract here, so backend or libc-call lowering must preserve both side effects and return values. The source path `sources/gcc/gcc/testsuite/gcc.c-torture/execute/strlen-6.c` is itself an integration point because GCC's regression infrastructure groups and schedules it by directory semantics and filename identity.

## Risks
Direct builtin usage means backend, middle-end, and target hook changes can alter semantics even when the surrounding C source looks stable. Output-based or return-value-based checks can be affected by libc behavior, target-specific builtin expansion, or freestanding versus hosted assumptions. String and memory cases are vulnerable to miscompilations in builtin folding, alias reasoning, or object-size inference where optimized calls differ from their library semantics.

## Test/Build Signals
No unusual DejaGnu metadata is present, so the default `gcc.c-torture/execute` compile-and-run flow is the primary build signal. A standalone `main` function confirms the file is self-checking at runtime and does not depend on an external driver. `abort`-based assertions provide the dominant pass/fail signal. Formatted output appears in the testcase, so successful execution may depend on both emitted text and the numeric return value from printing functions. Custom assertion-style macros compress multiple checks into a small runtime surface, which is typical for reduced regression reproducers.
