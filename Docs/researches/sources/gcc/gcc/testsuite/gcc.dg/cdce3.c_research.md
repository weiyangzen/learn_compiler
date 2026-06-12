# Research: sources/gcc/gcc/testsuite/gcc.dg/cdce3.c

## Purpose
Checks compile-time CDCE diagnostics for `sqrtf` on targets with a hardware sqrt instruction, using tree dumps rather than runtime comparison.

## Important APIs/Data Structures
Defined functions: `foo`. The important APIs are math builtins/libm entry points (`pow`, `log`, `sqrtf`), `errno`, and the DejaGnu dump scanners that inspect `cdce` and `optimized` dumps.

## Control Flow
The source only defines `foo` as a direct `sqrtf` wrapper. The meaningful flow happens in optimization: GCC should sink the math call behind error conditions and leave a tail-call shape visible in the dumps.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-require-effective-target hard_float, dg-require-effective-target sqrt_insn, dg-options "-O2 -fmath-errno -fdump-tree-cdce-details -fdump-tree-optimized", dg-final { scan-tree-dump "cdce3.c:12: \[^\n\r]* function call is shrink-wrapped into error conditions\." "cdce", dg-final { scan-tree-dump "sqrtf \\(\[^\n\r]*\\); \\\[tail call\\\]" "optimized", dg-skip-if "doesn't have a sqrtf insn" { mmix-*-*`. Depends on libm semantics plus targets where the requested dump passes and effective-target predicates are meaningful.

## Integration Points
Bridges front-end semantics (`errno`, libm calls) with middle-end conditional dead call elimination and final tree-dump inspection. Runtime and dump-based assertions must agree for the test to pass.

## Risks
Optimization around math calls and `errno` is notoriously target- and libc-sensitive. The test guards against unsound call elimination, but it is also vulnerable to dump-text churn and platform-specific libm edge behavior.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-O2 -fmath-errno -fdump-tree-cdce-details -fdump-tree-optimized"`. Relies on post-build dump or assembler scans.
