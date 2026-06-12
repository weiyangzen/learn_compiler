# Research: sources/gcc/gcc/flag-types.h

## Purpose
This header centralizes enum and bitmask type definitions for GCC command-line and optimization flags. It gives option parsing, diagnostics, middle-end passes, front ends, and target code a shared vocabulary for debug formats, sanitizer sets, LTO modes, hardening modes, vectorizer cost models, Fortran-specific options, OpenACC/OpenMP controls, and other flag-valued settings.

## Important APIs/Data Structures
- Debug-related enums and masks include `debug_info_type`, `debug_info_levels`, `ctf_debug_info_levels`, `debug_info_usage`, `debug_struct_file`, and `dwarf_gnat_encodings`, with bit definitions such as `DWARF2_DEBUG`, `BTF_DEBUG`, `CODEVIEW_DEBUG`, and `BTF_WITH_CORE_DEBUG`.
- Optimization and code-generation enums include `stack_reuse_level`, `hardcfr_noret`, `live_patching_level`, `reorder_blocks_algorithm`, `ira_algorithm`, `ira_region`, `excess_precision`, `permitted_flt_eval_methods`, `stack_check_type`, `callgraph_info_type`, `fp_contract_mode`, `scalar_storage_order_kind`, `vect_cost_model`, `auto_init_type`, and `zero_init_padding_bits_kind`.
- Sanitizer configuration is represented by `enum sanitize_code` bit values and `typedef uint64_t sanitize_code_type`.
- `zero_regs_flags` is a namespace of composable bit constants for register zeroing policy.
- LTO, linker, Fortran, inline string operation, control-flow protection, parloops, ranger, threader, OpenACC, and OpenMP option domains each have their own enums.

## Control Flow
This file has no runtime control flow. Its main behavior is compile-time: it defines symbolic values and bit combinations that generated option code and ordinary GCC sources use when storing and interpreting command-line flag state.

## Dependencies
- The definitions are guarded out for `IN_LIBGCC2`, `IN_TARGET_LIBS`, and `IN_RTS`, limiting them to compiler-side builds.
- Depends on standard integer widths for sanitizer masks that exceed 32 bits.
- Several comments document synchronization requirements with other GCC contracts, such as Fortran conversion values matching `gcc/fortran/libgfortran.h`.

## Integration Points
- Consumed by option machinery and by `flags.h`, which declares helper functions using `debug_info_type`.
- Sanitizer masks integrate with instrumentation passes and diagnostics that test individual bits or combined sets such as `SANITIZE_UNDEFINED`.
- Debug format enums and masks are used by debug output selection logic for DWARF, CTF, BTF, CodeView, and VMS.
- LTO, OpenACC, OpenMP, Fortran, vectorizer, hardening, and register-zeroing enums provide stable stored values for parsed flags and pass decisions.

## Risks
- Many values are ABI-like internal contracts: changing numeric enum values can break generated option handling, LTO streaming assumptions, or cross-file synchronization.
- Sanitizer flags use both `1UL` and `1ULL`; adding new flags requires care to avoid width overflow and overlapping bits.
- Combined masks such as `SANITIZE_UNDEFINED`, `CF_FULL`, and `RANGER_DEBUG_ALL` must be updated when their component domains change.
- Comments explicitly warn against adding more precombined debug format definitions, so new debug outputs should follow existing mask composition patterns.

## Test/Build Signals
- Build failures would appear in option parsing, debug output, sanitizer, or pass code if a name or type changes.
- Regression tests should exercise representative flags from each domain, especially debug format combinations, sanitizer combinations, LTO partition choices, and Fortran option values with external synchronization requirements.
- Static or generated option checks should catch duplicate sanitizer bits and invalid enum spellings used by `.opt` files.
