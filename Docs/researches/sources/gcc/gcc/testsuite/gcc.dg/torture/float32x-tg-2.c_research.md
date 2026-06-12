# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/float32x-tg-2.c

## Purpose
This wrapper instantiates the shared `_FloatN` test templates for width `32` as an `_FloatNx` variant. It exists to prove that GCC accepts the type spelling, emits the right ABI, and preserves runtime behavior for that exact format.

## Important APIs/Data Structures
Important APIs come from the included shared header and from the wrapper macros `WIDTH=32` and `EXT=1`. The real work is delegated to included helpers such as `floatn-tg-2.h`. Macros: `WIDTH`, `EXT`. Builtin surface: `__builtin_isinf_sign`.

## Control Flow
The translation unit sets the active format with preprocessor defines, includes the relevant shared test body, and inherits that file's `main` routine plus its ordered arithmetic or classification checks.

## Dependencies
Direct includes: `floatn-tg-2.h`. Local test helpers: `floatn-tg-2.h`.

## Integration Points
Integration points are the shared `floatn-*.h` templates, target-specific `dg-add-options` switches such as `float16` or `float128`, and effective-target predicates that ensure the runtime and library actually support the chosen format. Relevant DejaGnu hooks include `dg-do run `, `dg-options "" `, `dg-add-options float32x `, `dg-add-options ieee `, `dg-require-effective-target float32x_runtime `, `dg-require-effective-target double_float32xplus `.

## Risks
Risk centers on backend-specific lowering of `_FloatN` operations, library call selection, and differences between compile-time folding and runtime execution for edge values like NaNs, infinities, and subnormals.

## Test/Build Signals
This file is exercised in `run` mode. Build signals are the wrapper directives and include contract; runtime signals are inherited `abort` checks from the shared template and any target gating that skips unsupported configurations.
