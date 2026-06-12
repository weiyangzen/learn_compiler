# Research: sources/gcc/gcc/config/aarch64/driver-aarch64.cc

## Purpose
Implements AArch64 host CPU autodetection for `-march=native`, `-mcpu=native`, and `-mtune=native` in the GCC driver by parsing `/proc/cpuinfo` and mapping discovered cores and features onto GCC's internal architecture tables.

## Important APIs/Data Structures
Key structures are `aarch64_arch_extension`, `aarch64_core_data`, and `aarch64_arch_driver_info`. Major helpers include `get_arch_from_id`, `get_cpu_from_id`, `valid_bL_core_p`, `parse_field`, `find_field`, `split_words`, `readline`, `contains_core_p`, and the exported driver hook `host_detect_local_cpu`.

## Control Flow
`host_detect_local_cpu` determines whether the request is for arch/cpu/tune, opens `GCC_CPUINFO` or `/proc/cpuinfo`, parses implementer/variant/part/features fields, accumulates core IDs and feature flags, handles single-core and big.LITTLE cases separately, falls back to generic defaults when needed, and finally appends extension strings derived from detected ISA flags.

## Dependencies
Depends on GCC-generated tables from `aarch64-option-extensions.def`, `aarch64-cores.def`, and `aarch64-arches.def`, plus feature flag helpers from `aarch64-feature-deps.h` and the driver utility `aarch64_get_extension_string_for_isa_flags`.

## Integration Points
Integrated into the GCC driver spec machinery via `%:local_cpu_detect(args)`. Its outputs affect command-line substitution for native compilation and therefore feed directly into backend tuning and ISA selection.

## Risks
The parser assumes Linux `/proc/cpuinfo` field conventions and only supports limited big.LITTLE/core-variant combinations. Unknown implementers or feature-string drift can silently drop back to defaults, which is safe but may lose optimization fidelity.

## Test/Build Signals
Good signals are driver tests with mocked `GCC_CPUINFO`, native-option expansion tests, and coverage for single-core, big.LITTLE, and feature-detection cases. Robustness also depends on returning `NULL` cleanly when parsing fails.
