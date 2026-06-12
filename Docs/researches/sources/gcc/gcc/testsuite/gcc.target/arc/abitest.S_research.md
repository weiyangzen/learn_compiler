# Research: sources/gcc/gcc/testsuite/gcc.target/arc/abitest.S

## Purpose
This file is a hand-written ARC assembler test. It bypasses the C front end so the testsuite can validate ABI-sensitive entry/return sequences and exact instruction encodings directly at assemble time.

## Important APIs/data structures
Important macros include ENTRY, END.

## Control flow
There is effectively no high-level algorithmic control flow here. The file exists to provide declarations, macro-expanded templates, or exact instruction streams that downstream wrappers and DejaGnu directives validate.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between reduced ARC-specific C or assembly patterns and the backend passes responsible for combines, hazards, instruction length, and subtarget feature selection.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. ARC hazard, branch, and compact-encoding tests are particularly vulnerable to scheduler or combine regressions.

## Test/build signals
`dg-do`: assemble. `dg-options`: none. Primary signal: plain assembly acceptance with any follow-up assembler pattern checks.
