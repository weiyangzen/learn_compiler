# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/symver1.c

## Purpose
This testcase is compiled to probe GCC behavior around `symver1.c`. The code is intentionally shaped to feed an interprocedural analysis pass and then confirm the resulting IPA dump or optimized tree state. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- function `__attribute__((__symver__ ("foo@VER_2"))) __attribute__ ((__symver__ ("foo@VER_3"))) int foo()`
- GCC attribute usage `__attribute__((__symver__ ("foo@VER_2"))`
- GCC attribute usage `__attribute__((__symver__ ("foo@VER_3"))`

## Control Flow
- Primary flow centers on `__attribute__`, while the remaining declarations exist mainly to constrain optimization or diagnostics.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Harness directive `{ dg-skip-if "only works for ELF targets" { *-*-darwin* *-*-aix* } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-assembler ".symver.*foo, _?foo@VER_2" } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-assembler ".symver.*foo, _?foo@VER_3" } }` adds target gating, final scan checks, or required features.

## Integration Points
- Assembler scans tie the test to backend emission details, not just source-level semantics.

## Risks
- Target gating and feature requirements can turn apparent failures into skips, so results depend on the configured DejaGnu environment.
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.
- GCC-specific attributes or extensions are part of the mechanism, which intentionally reduces portability and raises maintenance coupling to GCC internals.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Final scan expectations: `scan-assembler` matches `.symver.*foo, _?foo@VER_2`; `scan-assembler` matches `.symver.*foo, _?foo@VER_3`.
