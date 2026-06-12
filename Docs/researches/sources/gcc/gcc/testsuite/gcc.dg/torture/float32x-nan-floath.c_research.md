# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/float32x-nan-floath.c

## Purpose
This wrapper instantiates the shared `_FloatN` test templates for width `32` as an `_FloatNx` variant. It exists to prove that GCC accepts the type spelling, emits the right ABI, and preserves runtime behavior for that exact format.

## Important APIs/Data Structures
Important APIs come from the included shared header and from the wrapper macros `WIDTH=32` and `EXT=1`. The real work is delegated to included helpers such as `floatn-nan-floath.h`. Macros: `WIDTH`, `EXT`.

## Control Flow
The translation unit sets the active format with preprocessor defines, includes the relevant shared test body, and inherits that file's `main` routine plus its ordered arithmetic or classification checks.

## Dependencies
Direct includes: `floatn-nan-floath.h`. Local test helpers: `floatn-nan-floath.h`.

## Integration Points
Integration points are the shared `floatn-*.h` templates, target-specific `dg-add-options` switches such as `float16` or `float128`, and effective-target predicates that ensure the runtime and library actually support the chosen format. Relevant DejaGnu hooks include `dg-do run `, `dg-options "-std=c23 -fsignaling-nans" `, `dg-add-options float32x `, `dg-add-options ieee `, `dg-require-effective-target float32x_runtime `, `dg-require-effective-target fenv_exceptions_double `.

## Risks
Risk centers on backend-specific lowering of `_FloatN` operations, library call selection, and differences between compile-time folding and runtime execution for edge values like NaNs, infinities, and subnormals.

## Test/Build Signals
This file is exercised in `run` mode. Build signals are the wrapper directives and include contract; runtime signals are inherited `abort` checks from the shared template and any target gating that skips unsupported configurations.
