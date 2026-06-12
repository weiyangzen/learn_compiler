# Research: sources/gcc/gcc/testsuite/gcc.target/arc/cmem-ld.inc

## Purpose
This `.inc` file is a shared ARC source template for multiple compact-memory tests. It centralizes the core load/store expression shape so several wrapper files can probe different section, mode, or bitfield variants against the same backend pattern.

## Important APIs/data structures
Named functions or wrappers include section, f. User-defined aggregates mentioned in the file are foo_type.

## Control flow
There is effectively no high-level algorithmic control flow here. The file exists to provide declarations, macro-expanded templates, or exact instruction streams that downstream wrappers and DejaGnu directives validate.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between reduced ARC-specific C or assembly patterns and the backend passes responsible for combines, hazards, instruction length, and subtarget feature selection.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. ARC hazard, branch, and compact-encoding tests are particularly vulnerable to scheduler or combine regressions.

## Test/build signals
`dg-do`: none. `dg-options`: none. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
