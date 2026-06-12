# Research: sources/gcc/gcc/config/aarch64/aarch64-simd-pragma-builtins.def

## Purpose
This definition file declares AArch64 SIMD pragma builtins, especially newer nonstreaming-only extensions such as FP8, LUT, and related vector operations, using a higher-level `ENTRY` abstraction over builtin signatures.

## Important APIs/data structures
- Front-level helper macros normalize categories like `ENTRY_BINARY`, `ENTRY_LOAD`, `ENTRY_TERNARY`, `ENTRY_UNARY_LANE`, and many family-specific expansion helpers such as `ENTRY_TERNARY_VLUT8`, `ENTRY_VDOT_FPM`, and `ENTRY_FMA_FPM`.
- `REQUIRED_EXTENSIONS` is repeatedly defined to gate groups of builtins on feature masks such as `AARCH64_FL_FAMINMAX`, `AARCH64_FL_LUT`, `AARCH64_FL_FP8`, `AARCH64_FL_FP8DOT2`, `AARCH64_FL_FP8DOT4`, and `AARCH64_FL_FP8FMA`.
- The visible builtin families include faminmax, LUT table operations, FP8 conversion and scaling, FP8 dot products, FP8 FMA, masked bit-select, combine, copy-lane, and additional SIMD groups later in the file.

## Control flow
- The file is declarative and macro-expanded by the builtin generator.
- It first redefines category macros into the canonical `ENTRY(...)` shape, then groups builtin declarations by extension requirement.
- The repeated `#define REQUIRED_EXTENSIONS ...` / `#undef REQUIRED_EXTENSIONS` pattern scopes feature gating per builtin cluster.

## Dependencies
- Depends on the include-site definition of `ENTRY` and on helper predicates like `nonstreaming_only(...)`.
- Integrates feature masks defined from the AArch64 option/feature system.
- Uses type names such as `mf8`, `f16q`, `u8q`, and tuple forms that must be defined by surrounding builtin-type infrastructure.

## Integration points
- Bridges pragma-generated or extension-specific intrinsic surfaces to the same backend builtin machinery used by standard SIMD intrinsics.
- Consumes feature identifiers from `aarch64-option-extensions.def`, especially the newer FP8/LUT-related flags.
- Ties into nonstreaming vs streaming execution policy through `nonstreaming_only`.

## Risks
- Feature gating errors could expose builtins on unsupported targets or hide valid ones.
- The macro layering is complex; mistakes in a family helper can replicate across many builtins.
- New FP8 and LUT forms are fast-moving architectural areas, so this file is particularly sensitive to spec evolution and naming churn.

## Test/build signals
- The pervasive `REQUIRED_EXTENSIONS` blocks are explicit build-time gating signals.
- Frontend intrinsic/pragma tests are the primary validation mechanism.
- The use of helper macros for bulk expansion suggests reviewers should verify representative generated cases, not just the macro definitions themselves.
