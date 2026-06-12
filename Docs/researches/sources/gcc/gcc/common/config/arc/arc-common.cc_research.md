# Research: sources/gcc/gcc/common/config/arc/arc-common.cc

## Purpose
This file provides shared ARC target-hook behavior for default option initialization, optimization defaults, warning-oriented option handling, and default target-flag composition.

## Important APIs/Data Structures
The main elements are `arc_option_init_struct`, `arc_option_optimization_table`, and `arc_handle_option`. The optimization table aggressively tunes size-related defaults, frame-pointer omission, section anchors, and ARC-specific size levels.

## Control Flow
Initialization sets the global `arc_cpu` selector to `PROCESSOR_NONE`. During option handling, the hook tracks repeated `-mcpu=` uses via a static `mcpu_seen` and warns if the user selects conflicting CPU values; it also warns on unsupported `-mmpy-option` values. The optimization table relies on ordering so later entries override earlier ones for special size cases.

## Dependencies
The code depends on ARC backend globals such as `arc_cpu`, target-flag macros including `MASK_NO_SDATA_SET` and `MASK_VOLATILE_CACHE_SET`, and GCC diagnostics.

## Integration Points
The hook is installed through `targetm_common` and therefore participates in generic option processing before ARC-specific later-stage overrides run.

## Risks
The file explicitly relies on evaluation order in `default_options`, which is easy to break if the table is refactored. The static `mcpu_seen` state also means behavior depends on option-processing sequence inside a compilation.

## Test/Build Signals
Signals include warnings on repeated conflicting `-mcpu=` options, expected size-oriented defaults, and successful compilation with the ARC target-flag initializer.
