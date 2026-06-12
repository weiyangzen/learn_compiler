# Research: sources/gcc/gcc/common/config/aarch64/aarch64-common.cc

## Purpose
This file is the shared AArch64 target-hook implementation for command-line option handling, architecture and CPU parsing, feature-set canonicalization, and driver-side rewriting of `-march` and `-mcpu` for assembler consumption.

## Important APIs/Data Structures
The core APIs are `aarch64_handle_option`, `aarch64_set_asm_isa_flags`, `aarch64_parse_extension`, `aarch64_parse_arch`, `aarch64_parse_cpu`, `aarch64_parse_tune`, `aarch64_validate_march`, `aarch64_validate_mcpu`, `aarch64_validate_mtune`, `aarch64_get_extension_string_for_isa_flags`, `aarch64_get_arch_string_for_assembler`, `aarch64_rewrite_march`, `aarch64_rewrite_mcpu`, and `is_host_cpu_not_armv8_base`. Key data structures are `aarch64_extension_info`, `aarch64_arch_info`, and `aarch64_processor_info`, populated from `aarch64-option-extensions.def`, `aarch64-arches.def`, and `aarch64-cores.def`.

## Control Flow
The option hook mostly records raw `-march`, `-mcpu`, and `-mtune` strings or toggles explicit target flags such as strict alignment and general-registers-only mode. Parsing then proceeds table-first: base architecture or CPU is matched, extension suffixes are scanned left-to-right, and feature dependencies are added or removed through `feature_deps`. Validation wrappers convert parse errors into diagnostics and hint lists. The rewrite path takes the rightmost user-supplied option, validates it, computes the minimal assembler-facing feature string, and returns an allocated rewritten argument. `is_host_cpu_not_armv8_base` is a small driver helper that distinguishes baseline Armv8-A and Cortex-A53 cases from more capable host CPUs.

## Dependencies
The file depends heavily on `config/aarch64/aarch64-feature-deps.h` for feature closure and alias logic, plus shared Arm-side helpers from `config/arm/aarch-common.h`. It also uses GCC diagnostics, option metadata, and target hooks from the common layer.

## Integration Points
`aarch64_override_options` in the backend is explicitly referenced as the place that resolves `-mcpu` shorthand semantics against `-march` and `-mtune`. The driver and assembler-spec paths use the rewrite helpers, while the hook initializer exports the AArch64 overrides through `targetm_common`.

## Risks
The fragile areas are feature aliasing and dependency closure: `+feature` and `+nofeature` must produce a minimal but correct assembler string, and the code relies on tables being topologically ordered. The rewrite helpers intentionally leak duplicated strings because the call chain does not free them; that is accepted locally but still a maintenance hazard. Table drift against assembler support or backend feature semantics would create subtle option mismatches.

## Test/Build Signals
The file exposes strong compile-time signals because it is generated from multiple `.def` tables and `feature_deps` contracts. Runtime-facing signals come from option-parsing diagnostics, correct canonicalization of rewritten `-march`/`-mcpu` arguments, and multilib or assembler selection behavior in AArch64 driver tests.
