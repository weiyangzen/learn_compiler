# Research: sources/gcc/gcc/testsuite/gcc.target/alpha/base-1.c

## Purpose
This file checks Alpha target feature selection such as BWX, CIX, FIX, or MAX. It exists to ensure target-specific attributes or command-line settings enable the expected instruction forms without collateral codegen changes.

## Important APIs/data structures
Named functions or wrappers include test_BASE, __builtin_alpha_implver, __builtin_alpha_rpcc, __builtin_alpha_amask, __builtin_alpha_cmpbge, __builtin_alpha_extbl, __builtin_alpha_extwl, __builtin_alpha_extll, __builtin_alpha_extql, __builtin_alpha_extwh, __builtin_alpha_extlh, __builtin_alpha_extqh, __builtin_alpha_insbl, __builtin_alpha_inswl, and 18 more.

## Control flow
The file keeps control flow minimal: almost no source-level branching. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
The file integrates target attributes or flags with Alpha feature gating. It confirms that enabling BWX, CIX, FIX, or MAX changes code generation at the intended call site rather than only at whole-file scope.

## Risks
The risk is incorrect feature gating: code that should require BWX, CIX, FIX, or MAX might be emitted unconditionally, or valid target-scoped code might stop matching the intended instruction set.

## Test/build signals
`dg-do`: link. `dg-options`: "-mcpu=ev4". Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
