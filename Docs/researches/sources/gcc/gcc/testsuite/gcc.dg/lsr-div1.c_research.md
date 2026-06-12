# Research: sources/gcc/gcc/testsuite/gcc.dg/lsr-div1.c

## Purpose
This testcase runs compiled code from `lsr-div1.c` to validate the generated behavior at execution time. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- GCC attribute usage `__attribute__((noinline))`

## Control Flow
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.
- Where `abort` appears, runtime execution treats that path as failure, so the valid path is the one that proves the compiler preserved the intended semantics.

## Dependencies
- Harness mode comes from `{ dg-do run }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -fdump-rtl-combine-all" }`, which enables the pass, dump stream, or target mode under test.
- Compiler behavior is steered by `{ dg-options "-O2 -fdump-rtl-combine-all -mtune=cortex-a53" { target aarch64*-*-* } }`, which enables the pass, dump stream, or target mode under test.
- External functions `abort` must resolve from the runtime or companion translation units.
- Harness directive `{ dg-require-effective-target int32plus }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-rtl-dump "\\(set \\(subreg:DI \\(reg:SI" "combine" { target aarch64*-*-* } } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-rtl-dump "\\(lshiftrt:DI \\(reg:DI" "combine" { target aarch64*-*-* } } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-rtl-dump "\\(const_int 37 " "combine" { target aarch64*-*-* } } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-rtl-dump "\\(const_int 34 " "combine" { target aarch64*-*-* } } }` adds target gating, final scan checks, or required features.

## Integration Points
- `extern` declarations make symbol visibility, aliasing, and cross-unit linkage part of the observed behavior.

## Risks
- Target gating and feature requirements can turn apparent failures into skips, so results depend on the configured DejaGnu environment.
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.
- GCC-specific attributes or extensions are part of the mechanism, which intentionally reduces portability and raises maintenance coupling to GCC internals.

## Test/Build Signals
- Primary mode signal: `{ dg-do run }`.
- Build configuration signal: `{ dg-options "-O2 -fdump-rtl-combine-all" }`.
- Build configuration signal: `{ dg-options "-O2 -fdump-rtl-combine-all -mtune=cortex-a53" { target aarch64*-*-* } }`.
- Final scan expectations: `scan-rtl-dump` matches `\\(set \\(subreg:DI \\(reg:SI` in `combine`; `scan-rtl-dump` matches `\\(lshiftrt:DI \\(reg:DI` in `combine`; `scan-rtl-dump` matches `\\(const_int 37 ` in `combine`; `scan-rtl-dump` matches `\\(const_int 34 ` in `combine`.
- Any reachable `abort` call is a negative runtime signal, so successful execution proves the optimized program still respects the testcase invariant.
