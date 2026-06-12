# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dup_f64.c

## Purpose
Validates scalar floating-point duplication in `dup_f64.c` for `f64` vectors, including constant materialization and the `_m`, `_z`, and `_x` predication families. The file is less about arithmetic and more about which instruction form the backend chooses for easy immediates, awkward immediates, and register-sourced scalars.

## Important APIs/data structures
Exercises `svdup_n_f64`, `svdup_f64`, and the predicated suffix variants. `TEST_UNIFORM_Z` covers literal constants while `TEST_UNIFORM_ZD` covers a scalar source arriving in `d4` as type `double`.

## Control flow
The file groups cases by predication mode: unpredicated first, then `_m`, `_z`, and `_x`. Within each group it alternates between directly encodable literals, values that need temporary vector construction followed by `dup`, and one scalar-register case. The expected regex documents the exact strategy for each constant bucket.

## Dependencies
All files include `test_sve_acle.h`, which defines `INVOKE` and the `TEST_*` macro wrappers used to build callable test functions in both `TEST_FULL` and overload modes. The leading `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the block comments become assembly regex expectations checked by the GCC testsuite harness. These files rely on the SVE backend’s constant-lowering rules for floating values, not just on a generic `dup` expander.

## Integration points
They connect ACLE floating duplication builtins to immediate-folding logic, predication handling, and scalar FP register moves in the AArch64 backend.

## Risks
Constant-lowering heuristics are a common source of churn. A backend improvement can legitimately change from a literal move to a pool load or vice versa, so these tests intentionally lock down the current canonical form. Masked forms also risk semantic drift if `_m` and `_z` prefixes are confused.

## Test/build signals
The build signal is purely the asm pattern match for each generated function body. There is no runtime execution path.
