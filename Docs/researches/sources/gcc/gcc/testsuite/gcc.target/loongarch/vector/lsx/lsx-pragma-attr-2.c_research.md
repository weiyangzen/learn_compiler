# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-pragma-attr-2.c

## Purpose
This file is the pragma-based counterpart to `lsx-func-attr-2.c`: it verifies that `#pragma GCC target ("no-lsx")` disables LSX builtins inside the affected function.

## Important APIs/data structures
It defines the same `v4i32` vector type and external operands `a`, `b`, and `c`. The provoking API is again `__builtin_lsx_vadd_w`.

## Control flow
After `#pragma GCC target ("no-lsx")`, `test` performs a single builtin vector add assignment. GCC is expected to reject the builtin at compile time, and the file anchors that expectation with a `dg-error` annotation on the statement.

## Dependencies
This depends on pragma-driven target option state, builtin enablement checks, and consistent interaction between the pragma mechanism and the LSX feature gate.

## Integration points
It validates a second route for per-scope target overrides. Together with the function-attribute variant, it checks that both target-override mechanisms feed the same builtin availability logic.

## Risks
The test is narrow and diagnostic-text sensitive. It proves the compile-time gate exists, but only for one builtin and one pragma placement pattern.

## Test/build signals
Expected behavior is a compile-time error at the marked call with the builtin-not-enabled message. If compilation succeeds, the pragma is not being enforced correctly for LSX builtins.
