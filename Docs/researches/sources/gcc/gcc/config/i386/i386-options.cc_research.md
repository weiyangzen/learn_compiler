# Research: sources/gcc/gcc/config/i386/i386-options.cc

## Purpose
This file is the x86 backend's main target-option implementation for GCC. It turns user-facing `-m...` and target attribute inputs into normalized backend state, computes ISA/tuning feature masks, manages function-specific target option snapshots, validates x86-specific attributes, and exposes small integration hooks such as offload option synthesis and Rust/JIT-adjacent target metadata formatting helpers.

## Important APIs/data structures
- `ix86_target_opts`: small `{ option, mask }` table entries used to map option spellings to ISA/flag bitmasks for printing and OpenMP trait queries.
- `isa_opts[]` and `isa2_opts[]`: ordered lookup tables for primary and secondary ISA masks. Ordering matters because implication-heavy options need to print before their implied subsets.
- `ix86_tune_features[X86_TUNE_LAST]` and `ix86_arch_features[X86_ARCH_LAST]`: global feature vectors derived from processor masks and later consumed by code generation and pass-gating logic elsewhere in the backend.
- `processor_cost_table[]`: maps `enum processor_type` to the tuning/cost model used for alignment defaults, scheduler knobs, vector-width preferences, and stringop strategy defaults.
- `ix86_target_string(...)`: formats active x86 options into a readable `-m...` string. It is used by debug printing and option snapshots.
- `ix86_function_specific_save`, `ix86_function_specific_restore`, `ix86_function_specific_post_stream_in`, `ix86_function_specific_print`: serialize and restore per-function target state through `cl_target_option`.
- `ix86_valid_target_attribute_tree` and `ix86_valid_target_attribute_p`: parse `target(...)` and `target_clones(...)` attributes, build function-specific option trees, and cache common results.
- `ix86_option_override_internal(...)`: central override/validation routine that reconciles ABI mode, ISA flags, tune/arch aliases, defaults, implied flags, sanitizer restrictions, code-model rules, vector width defaults, stack settings, stack protector configuration, and pass-related target flags.
- `ix86_set_current_function(...)`: switches backend globals when the compiler enters a function with function-specific target options and also enforces special restrictions for interrupt/no-caller-saved code.
- `ix86_gnu_attributes[]`: x86-specific attribute table registering calling-convention, ABI, interrupt, branch-hardening, struct-layout, fentry, and related handlers.

## Control flow
- Startup path:
  `ix86_option_override()` calls `ix86_option_override_internal(true, &global_options, &global_options_set)`.
- In the override routine:
  ABI bits are normalized first (`-m32/-m64/-mx32/-m16` interactions), then subtarget hooks run, then tune/arch strings are defaulted and validated against `processor_alias_table`.
- Architecture selection:
  Matching `-march=` assigns `ix86_arch`, `ix86_schedule`, default tune, PTA-derived implied ISA bits, x87 defaults, APX defaults, and prefetch hints. Invalid names produce candidate-based diagnostics.
- Tune selection:
  Matching `-mtune=` assigns `ix86_tune`, then `set_ix86_tune_features()` rebuilds `ix86_tune_features`, optionally prints them, and applies `-mtune-ctrl=`, `mgather`, and `mscatter` overrides.
- Post-selection reconciliation:
  The file recomputes optimization-level-dependent defaults, selects `ix86_tune_cost` and `ix86_cost`, validates option ranges such as `-mregparm`, preferred/incoming stack boundary settings, stack protector register/offset strings, `-mfpmath`, code models, and stringop strategy specifications, and enables implied ISA bits like `popcnt`, `crc32`, or `lzcnt`.
- Function-specific attributes:
  `ix86_valid_target_attribute_inner_p()` tokenizes comma-separated attribute strings, recognizes negated forms, updates `gcc_options`, and reruns `ix86_option_override_internal(false, ...)` before emitting a target option node.
- Per-function entry:
  `ix86_set_current_function()` restores the target tree for the current function, updates machine-level call ABI / interrupt / indirect-branch behavior, and reinitializes registers if ABI or saved-register policy changed.
- Attribute handlers:
  Individual handlers validate combinations such as `fastcall` vs `cdecl`, `interrupt` vs `naked`, `ms_abi` vs `sysv_abi`, and branch-hardening string arguments before `ix86_gnu_attributes[]` exposes them to GCC's attribute machinery.

## Dependencies
- Heavy dependence on GCC core option/target infrastructure: `gcc_options`, `cl_target_option`, `build_target_option_node`, `cl_target_option_restore`, `generate_option`, `set_option`, `opt_enum_arg_to_value`, diagnostics helpers, and target globals save/restore.
- Pulls in x86 tuning/cost descriptions from `x86-tune.def`, `x86-tune-costs.h`, `i386-isa.def`, and processor alias tables declared elsewhere in the backend.
- Uses global backend state from surrounding i386 code such as `ix86_indirect_branch`, `ix86_function_return`, `ix86_cost`, `processor_names`, register tables, and target macros like `TARGET_AVX`.
- Integrates with GCC tree and cgraph layers for attributes, SIMD clones, and function-specific nodes.
- Includes generated GC metadata via `gt-i386-options.h`.

## Integration points
- Frontend/driver options:
  this is the main sink for x86 `-m...` switches after generic option decoding.
- Function multiversioning and pragmas:
  `target(...)`, `target_clones(...)`, and SIMD clone adjustment all reuse this file's validation/build path.
- Pass pipeline:
  option results feed pass gating indirectly through flags like `MASK_VZEROUPPER`, `MASK_STV`, AVX split-load/store toggles, and vector-width defaults.
- OpenMP:
  `ix86_omp_device_kind_arch_isa()` answers trait queries by inspecting the current arch/ISA masks.
- Offloading:
  `ix86_offload_options()` emits host ABI options for offload consumers.
- Debugging and dumps:
  `ix86_target_string()` and `ix86_function_specific_print()` expose concise summaries of effective backend state.
- Attribute registration:
  `ix86_gnu_attribute_table` is exported for the target's GNU attribute namespace.

## Risks
- This file is stateful and mutates many globals; ordering bugs in `ix86_option_override_internal()` can silently change ABI, tuning, or legality rules.
- Many defaults are conditional on target mode, optimization level, sanitizer state, and whether an option was explicitly set. Regressions can easily appear only for specific combinations such as x32, SEH, PIC code models, or interrupt handlers.
- `target(...)` parsing shares logic with command-line processing but runs with `main_args_p=false`; differences between the two modes are intentional in places and easy to break.
- The file encodes large alias tables and implication rules by hand. Missing updates when new ISA bits are added can desynchronize diagnostics, printing, Rust/JIT feature export, or OpenMP trait answers.
- Function-context switching in `ix86_set_current_function()` depends on cached target trees and saved globals; stale cache behavior would miscompile multiversioned or attribute-annotated functions.

## Test/build signals
- The file includes `selftest.h` and `selftest-rtl.h`, which signals that x86 option logic participates in GCC's internal selftest-enabled builds even though no selftests live directly here.
- Build-time sanity checks include `STATIC_ASSERT(ARRAY_SIZE(processor_cost_table) == PROCESSOR_max)` and runtime `gcc_assert` checks around enum/value preservation and option-node invariants.
- Error/warning paths cover invalid CPU names, unsupported ABI/code-model combinations, malformed attribute strings, stack-boundary ranges, and illegal ISA/mode pairings, so tests that exercise `-march`, `-mtune`, `target(...)`, and sanitizer/code-model combinations are the main regression signal.
- Successful compilation of the x86 backend depends on generated headers and enum/table alignment; mismatches in `processor_alias_table`, `x86-tune.def`, or `i386-isa.def` would surface here quickly during build.
