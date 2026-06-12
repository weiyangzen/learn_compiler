# Research: sources/gcc/gcc/testsuite/gcc.target/alpha/max-1.c

## Purpose
This file checks Alpha target feature selection such as BWX, CIX, FIX, or MAX. It exists to ensure target-specific attributes or command-line settings enable the expected instruction forms without collateral codegen changes.

## Important APIs/data structures
Named functions or wrappers include test_MAX, __builtin_alpha_pklb, __builtin_alpha_pkwb, __builtin_alpha_unpkbl, __builtin_alpha_unpkbw, __builtin_alpha_minub8, __builtin_alpha_minsb8, __builtin_alpha_minuw4, __builtin_alpha_minsw4, __builtin_alpha_maxub8, __builtin_alpha_maxsb8, __builtin_alpha_maxuw4, __builtin_alpha_maxsw4, __builtin_alpha_perr, and 1 more.

## Control flow
The file keeps control flow minimal: almost no source-level branching. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
The file integrates target attributes or flags with Alpha feature gating. It confirms that enabling BWX, CIX, FIX, or MAX changes code generation at the intended call site rather than only at whole-file scope.

## Risks
The risk is incorrect feature gating: code that should require BWX, CIX, FIX, or MAX might be emitted unconditionally, or valid target-scoped code might stop matching the intended instruction set.

## Test/build signals
`dg-do`: link. `dg-options`: "-mcpu=pca56". Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
