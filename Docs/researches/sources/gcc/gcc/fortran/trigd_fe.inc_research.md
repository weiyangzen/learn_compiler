# Research: sources/gcc/gcc/fortran/trigd_fe.inc

## Purpose
`trigd_fe.inc` is a frontend-side configuration stub that instantiates degree-valued trigonometric simplification logic for MPFR arithmetic. It adapts the shared `libgfortran` `trigd.inc` template to gfortran’s compile-time constant-folding environment rather than the runtime library environment.

## Important APIs/Data Structures
- Macro contract before including the shared template:
  - `FTYPE mpfr_t`, `RETTYPE void`, `ITYPE mpz_t`.
  - `ISFINITE(x)` mapped to `mpfr_number_p(x)`.
  - `D2R(x)` mapped to `deg2rad(x)`.
  - Feature enables: `ENABLE_SIND`, `ENABLE_COSD`, `ENABLE_TAND`.
  - Function names: `SIND simplify_sind`, `COSD simplify_cosd`, `TAND simplify_tand`.
  - Special constant helper: `SET_COSD30(x)` computes `sqrt(3)/2` in MPFR.
- Forward declarations for the instantiated simplifiers:
  - `static void simplify_sind (mpfr_t);`
  - `static void simplify_cosd (mpfr_t);`
  - `static void simplify_tand (mpfr_t);`

## Control Flow
- This file has almost no standalone control flow; its main action is macro specialization followed by `#include "../../libgfortran/intrinsics/trigd.inc"`.
- The included template expands into concrete simplifier implementations using the types, helper macros, and feature toggles defined here.
- Because `RETTYPE` is `void` and `RETURN(x)` is a no-op wrapper, the generated functions mutate their MPFR destination argument in place, matching frontend constant-folder conventions.

## Dependencies
- Depends on MPFR (`mpfr_t`, `mpfr_set_ui`, `mpfr_sqrt`, `mpfr_div_ui`, `mpfr_number_p`) and GMP integer type `mpz_t`.
- Depends on frontend helpers/macros visible at include site, especially `deg2rad` and `GFC_RND_MODE`.
- Shares its real algorithm body with `../../libgfortran/intrinsics/trigd.inc`, so correctness here is mostly about choosing the right macro bindings.

## Integration Points
- Used by the frontend constant-folding path for degree-based trigonometric intrinsics, allowing gfortran to reuse runtime-library simplification logic at compile time.
- Keeps frontend and libgfortran behavior aligned by sourcing both from the same template rather than duplicating the identities and special-angle handling.

## Risks
- This file is template glue, so most failures come from interface mismatch rather than algorithm design: wrong macro names, wrong mutability assumptions, or missing helper definitions at the include site.
- Because it relies on an external include template, upstream changes in `trigd.inc` can silently invalidate this stub if the expected macro contract changes.
- Numeric edge-case behavior depends on MPFR semantics and the exact rounding mode supplied through `GFC_RND_MODE`; frontend/runtime divergence is possible if either side changes independently.

## Test/Build Signals
- Build signal: template-contract mistakes usually fail immediately at compile time when `trigd.inc` expands against missing or incompatible macros.
- Functional signal: regressions show up in constant-folding tests for `SIND`, `COSD`, and `TAND`, especially special angles like `30`, non-finite inputs, and exact simplification cases.
- Consistency signal: useful validation compares frontend-folded results against libgfortran runtime evaluation for the same degree-valued intrinsic inputs.
