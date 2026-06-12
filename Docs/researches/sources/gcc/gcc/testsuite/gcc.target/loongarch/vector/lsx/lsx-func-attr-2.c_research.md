# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-func-attr-2.c

## Purpose
This negative test verifies that a function-level `target("no-lsx")` attribute disables LSX builtins even when the translation unit is compiled with `-mlsx`.

## Important APIs/data structures
It defines `v4i32` with GNU `vector_size(16)` and `aligned(16)` attributes and declares external vectors `a`, `b`, and `c`. The key API is `__builtin_lsx_vadd_w`, used specifically to provoke a diagnostic.

## Control flow
`test` contains a single assignment `a = __builtin_lsx_vadd_w (b, c);`. Because the function is annotated with `__attribute__((target("no-lsx")))`, GCC is expected to reject that builtin at compile time. The test embeds the expected `dg-error` text at the call site.

## Dependencies
It depends on GCC's per-function target attribute machinery, builtin enablement checks, and LSX target option handling. No runtime support or headers are needed.

## Integration points
This file exercises the option-resolution path where translation-unit defaults and function-local target attributes conflict. It checks that builtin availability follows the effective function target, not just the command-line baseline.

## Risks
The test is tied to the exact diagnostic wording `"built-in function '__builtin_lsx_vadd_w' is not enabled"`, so message rephrasing can cause churn. It covers only one representative builtin, so broader attribute bugs could still exist outside this shape.

## Test/build signals
Compilation must fail at the annotated line with the expected error. A successful compile would mean LSX disablement leaked, while a different diagnostic could indicate behavior drift in GCC's target-attribute error path.
