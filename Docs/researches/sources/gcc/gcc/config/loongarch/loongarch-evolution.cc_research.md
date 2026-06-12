# Research: sources/gcc/gcc/config/loongarch/loongarch-evolution.cc

## Purpose
This generated source file materializes runtime arrays that describe LoongArch ISA-evolution features. Those arrays let other modules map feature indices to option masks, predefined macro names, and architecture version numbers.

## Important APIs/data structures
- `int la_evo_feature_masks[N_EVO_FEATURES]`: feature-index to option-mask mapping.
- `const char *la_evo_macro_name[N_EVO_FEATURES]`: feature-index to predefined macro name mapping.
- `int la_evo_version_major[N_EVO_FEATURES]`
- `int la_evo_version_minor[N_EVO_FEATURES]`

## Control flow
There is no dynamic control flow. The file is pure data definition: each array is initialized in feature-enum order and later consumed by macro-definition logic and native feature/version computations.

## Dependencies
- `options.h` for `OPTION_MASK_ISA_*` constants.
- `loongarch-evolution.h` for array declarations and `N_EVO_FEATURES`.
- Generated-source pipeline from `isa-evolution.in`.

## Integration points
- `loongarch-c.cc` scans these arrays to define or undefine evolution preprocessor macros and to compute `__loongarch_version_major/minor`.
- `loongarch-evolution.h` provides the matching enum order and feature predicates.
- Native probing in `loongarch-cpu.cc` uses the related `cpucfg_map` to populate compatible evolution bitsets that these arrays interpret at the frontend level.

## Risks
- Array order must stay exactly aligned with `enum { EVO_* }` in `loongarch-evolution.h`; any mismatch would scramble feature names and masks.
- Version numbers are duplicated here as plain integers. If architecture versioning changes, stale generator output would misstate frontend macros even if backend feature bits are correct.

## Test/build signals
- Generated-file freshness is the main build signal.
- Preprocessor tests that inspect macros like `__loongarch_frecipe` and version macros indirectly validate these arrays.
