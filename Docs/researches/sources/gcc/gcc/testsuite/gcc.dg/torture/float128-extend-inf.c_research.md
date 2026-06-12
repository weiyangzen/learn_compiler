# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/float128-extend-inf.c

## Purpose
This wrapper instantiates the shared `_FloatN` test templates for width `parameterized` as an `_FloatN` variant. It exists to prove that GCC accepts the type spelling, emits the right ABI, and preserves runtime behavior for that exact format.

## Important APIs/Data Structures
Important APIs come from the included shared header and from the wrapper macros `WIDTH=parameterized` and `EXT=unknown`. The real work is delegated to included helpers such as none beyond the translation unit itself. Functions: `main`. Builtin surface: `__builtin_inff`, `__builtin_inf`, `__builtin_infl`, `__builtin_isinf`, `__builtin_signbit`.

## Control Flow
The translation unit sets the active format with preprocessor defines, includes the relevant shared test body, and inherits that file's `main` routine plus its ordered arithmetic or classification checks.

## Dependencies
This translation unit is mostly self-contained and depends on GCC builtin handling plus the standard headers it includes.

## Integration Points
Integration points are the shared `floatn-*.h` templates, target-specific `dg-add-options` switches such as `float16` or `float128`, and effective-target predicates that ensure the runtime and library actually support the chosen format. Relevant DejaGnu hooks include `dg-do run `, `dg-require-effective-target __float128 `, `dg-require-effective-target base_quadfloat_support `, `dg-add-options __float128 `.

## Risks
Risk centers on backend-specific lowering of `_FloatN` operations, library call selection, and differences between compile-time folding and runtime execution for edge values like NaNs, infinities, and subnormals.

## Test/Build Signals
This file is exercised in `run` mode. Build signals are the wrapper directives and include contract; runtime signals are inherited `abort` checks from the shared template and any target gating that skips unsupported configurations.
