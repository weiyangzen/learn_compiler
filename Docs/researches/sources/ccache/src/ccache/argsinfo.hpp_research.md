# Research: sources/ccache/src/ccache/argsinfo.hpp

## Purpose
This header defines `ArgsInfo`, the central metadata structure that stores facts inferred from a compiler command line after argument processing.

## Important APIs/Data Structures
- `ArgsInfo` fields cover:
  - input/output paths (`orig_input_file`, `input_file`, `output_obj`, `output_dep`, `output_dwo`, etc.)
  - language and preprocessing state (`actual_language`, `preprocess_input_file`, `output_is_precompiled_header`)
  - feature flags (`generating_dependencies`, `generating_debuginfo`, `using_lto`, `using_precompiled_header`, `profile_use`, `profile_generate`)
  - specialized side outputs (`output_su`, `output_ci`, `output_ipa`, `output_al`)
  - dependency and relocation metadata (`dependency_target`, `debug_prefix_maps`, `coverage_prefix_maps`)
  - architecture-specific state (`arch_args`, `xarch_args`)

## Control Flow
The header contains data definitions only. In practice the structure is zero-initialized/reset at the start of `process_args` and then incrementally populated as options and filenames are interpreted.

## Dependencies
It depends on `ccache/util/args.hpp` and standard filesystem/container types.

## Integration Points
- Populated primarily by `argprocessing.cpp`.
- Read later by compilation, dependency, logging, and cache-key generation code across ccache.

## Risks
This struct is broad and stateful, so field interactions are subtle. Adding new compiler features often requires coordinated updates in multiple later consumers, not just the argument parser.

## Test/Build Signals
The main signal is behavioral: correctly populated fields must lead to proper cache decisions, file naming, and compiler invocation in integration tests.
