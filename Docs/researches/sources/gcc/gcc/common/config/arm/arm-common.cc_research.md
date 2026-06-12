# Research: sources/gcc/gcc/common/config/arm/arm-common.cc

## Purpose
This file is the shared ARM hook and driver-support implementation for exception-unwind policy, CPU and architecture name parsing, feature-extension handling, canonical `-march` generation for multilibs, assembler-facing option rewriting, BE8 linker selection, and automatic `-mfpu` derivation.

## Important APIs/Data Structures
Important entry points are `arm_except_unwind_info`, `arm_rewrite_selected_cpu`, `arm_rewrite_mcpu`, `arm_rewrite_selected_arch`, `arm_rewrite_march`, `arm_target_mode`, `arm_parse_cpu_option_name`, `arm_parse_arch_option_name`, `arm_parse_option_features`, `arm_initialize_isa`, `arm_canon_arch_option`, `arm_canon_arch_multilib_option`, `arm_be8_option`, and `arm_asm_auto_mfpu`. The local `candidate_extension` helper class supports canonical extension selection. Data tables come from included CPU, architecture, and FPU descriptions such as `arm-cpu-cdata.h`.

## Control Flow
The file has several distinct flows. Exception handling first resolves SJLJ, ARM EABI unwind tables, DWARF2, or a compatibility fallback. Driver rewrite helpers trim or sort `+extension` strings so the assembler receives only supported and alphabetically ordered architecture modifiers. Parsing helpers scan CPU or architecture tables, emit diagnostics with near-match hints, and update ISA bitmaps from `+feature` modifiers. `arm_canon_arch_option_1` is the heaviest path: it collects `arch`, `cpu`, `fpu`, and `abi` inputs, derives the effective ISA bitmap, strips ignored multilib-only bits when requested, then reconstructs the minimal canonical architecture string from required extension candidates. `arm_be8_option` converts endian and architecture context into an optional `--be8` linker flag, and `arm_asm_auto_mfpu` infers the assembler's `-mfpu=` argument from the final architecture ISA set.

## Dependencies
The implementation depends on `sbitmap` operations, GCC diagnostics, configuration defaults from `configargs.h`, and the backend's architecture/FPU description tables. It also assumes backend-specific ISA feature enumerations and extension metadata remain consistent.

## Integration Points
This file is deeply tied into the GCC driver and multilib-selection logic. The canonicalization functions exist specifically to stabilize multilib matching, while the rewrite helpers and auto-FPU logic bridge gaps between compiler semantics and assembler option syntax.

## Risks
The main risks are subtle canonicalization bugs and state reconstruction mistakes. The code uses static buffers for some rewrite helpers, relies on consistent feature-table ordering, and mixes architecture defaults with user overrides, ABI mode, and FPU state. A mismatch here can produce the wrong assembler flags or multilib directory even if option parsing appears to succeed.

## Test/Build Signals
Useful signals are ARM option-parsing diagnostics, stable canonical `-march` strings across equivalent inputs, correct `-mthumb`/`-marm` mode inference, correct `--be8` emission, and consistent auto-generated `-mfpu=` options in driver and multilib tests.
