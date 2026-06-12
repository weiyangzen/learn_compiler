# Research: sources/gcc/gcc/opts.cc

## Purpose
`opts.cc` is GCC's common command-line option implementation unit. It owns option-state initialization, optimization-level defaulting, common option handling, post-parse normalization, help/diagnostic URL generation, and a set of option-specific parsers for debug formats, sanitizers, math flags, alignment arguments, and diagnostic configuration.

## Important APIs/data structures
- `debug_set_to_format`, `debug_set_count`, `debug_set_names`, `btf_debuginfo_p`, `ctf_debuginfo_p`, `codeview_debuginfo_p`, `dwarf_debuginfo_p`, `dwarf_based_debuginfo_p`: utility layer around `write_symbols` debug-format bitmasks.
- `set_struct_debug_option`: parses `-femit-struct-debug-detailed` into `gcc_options::x_debug_struct_ordinary` and `x_debug_struct_generic`.
- `init_opts_obstack`, `init_options_struct`: bootstrap option storage and initialize a `gcc_options` instance from `global_options_init` plus target defaults.
- `default_options_optimization`, `maybe_default_option`, `maybe_default_options`: prescan decoded options for `-O*` mode and apply `default_options_table` plus target optimization defaults through `handle_generated_option`.
- `finish_options`: the main post-parse finalizer; reconciles dependent flags, enables implied defaults, disables invalid combinations, and issues warnings/errors.
- `diagnose_options`: secondary validation pass for architecture-sensitive incompatibilities.
- `common_handle_option`: large dispatcher for common options after decode, including diagnostics, sanitizers, debug formats, profile modes, and many deferred-option placeholders.
- `set_fast_math_flags`, `set_unsafe_math_optimizations_flags`, `fast_math_flags_set_p`, `fast_math_flags_struct_set_p`: encode implication rules for fast-math families.
- `set_debug_level`, `decode_d_option`, `enable_warning_as_error`: focused parsers for debug formats, `-d` debugging switches, and `-Werror=` remapping.
- `gen_command_line_string`, `gen_producer_string`: build filtered option strings for producer/debug metadata.
- Selftests under `#if CHECKING_P`: `test_get_option_url_suffix`, `test_enum_sets`, exported through `opts_cc_tests`.

Key file-local state includes `flag_canon_prefix_map`, `flag_stack_protector_set_by_fhardened_p`, `debug_type_masks`, `df_set_names`, and the large `default_options_table`.

## Control flow
- Initialization begins with `init_opts_obstack`, then `init_options_struct`, which asserts the obstack is ready, copies `global_options_init`, zeroes `opts_set`, seeds target defaults, and calls `targetm_common.option_init_struct`.
- Optimization processing is intentionally split:
  - `default_options_optimization` prescans decoded options for `-O`, `-Os`, `-Oz`, `-Ofast`, `-Og`, and `-fopenacc`.
  - It computes optimization mode, applies built-in defaults from `default_options_table`, then applies target-specific optimization defaults.
- Per-option handling later flows through `common_handle_option`, which switches on `decoded->opt_index`.
  - Some cases mutate `gcc_options` immediately.
  - Some call helper parsers such as `parse_sanitizer_options`, `set_debug_level`, `decode_d_option`, `parse_and_check_patch_area`, and `enable_fdo_optimizations`.
  - Some options are deliberately marked deferred and handled elsewhere.
  - The function ends by calling `common_handle_option_auto`, so generated/Var-based assignments still run even when explicit custom handling exists.
- `finish_options` runs after decode and target hooks. It normalizes dump naming, debug/selftest behavior, PIC/PIE/stack-protector defaults, LTO constraints, sanitizer conflicts, live-patching restrictions, vectorizer defaults, var-tracking behavior, and syntax-only effects, then calls `diagnose_options`.
- `diagnose_options` performs architecture-sensitive checks that can apply both to command-line parsing and optimize/target attributes, especially for block partitioning versus exceptions/unwind/named-section support.
- Metadata generation flows through `get_option_url_suffix` and `gcc_diagnostic_option_id_manager::get_option_url`, then `gen_command_line_string`/`gen_producer_string` for producer strings.

## Dependencies
- Core compiler/runtime headers: `config.h`, `system.h`, `coretypes.h`, `tm.h`, `flags.h`.
- Option contracts: `opts.h`, generated option tables such as `cl_options`, `cl_enums`, and option codes used throughout.
- Diagnostics stack: `diagnostic.h`, `opts-diagnostic.h`, `diagnostics/color.h`, `diagnostics/sink.h`.
- Target integration: `common/common-target.h` via `targetm_common`.
- Utility helpers: `spellcheck.h`, `opt-suggestions.h`, `file-prefix-map.h`, `version.h`, `selftest.h`.
- The file assumes global state and generated declarations from the broader GCC option system, especially `global_options_init`, `write_symbols`, `PREFERRED_DEBUGGING_TYPE`, `OPT_*` enumerators, sanitizer flags, and target hooks.

## Integration points
- `opts.h` declares the public functions and data consumed by drivers, front ends, and target code.
- `decode_options` and `handle_generated_option` are declared in `opts.h` and use this file's `common_handle_option`, defaulting helpers, and finalization logic as part of the global option pipeline.
- `targetm_common` hooks are invoked during initialization, optimization defaulting, split-stack support checks, unwind classification, and target-specific option override behavior.
- Diagnostic managers call `get_option_name`/`get_option_url` to render user-facing warning options and documentation links.
- Producer/debug metadata generation uses `gen_command_line_string` and `gen_producer_string`.
- The selftest harness integrates through `opts_cc_tests`.

## Risks
- `common_handle_option` is a very large switch; adding new common options here is prone to omissions in implication handling, deferred handling, or post-finalization interactions.
- `finish_options` centralizes many cross-option invariants. New option families can silently conflict unless explicit checks are added there or in `diagnose_options`.
- Debug-format selection relies on bitmask combinations with special-case coexistence for DWARF+CTF and DWARF+BTF; extending supported combinations risks subtle regressions.
- Producer-string filtering in `gen_command_line_string` is hand-maintained. New options may leak into or be omitted from emitted producer metadata unintentionally.
- Several features depend on compile-time configuration macros (`ENABLE_LTO`, `HAVE_LTO_PLUGIN`, `DWARF2_DEBUGGING_INFO`, `CHECKING_P`), so behavior varies materially by build.
- The selftest `test_enum_sets` iterates generated enum metadata and appears sensitive to correct indexing and option-table invariants; generated-table changes can break it in non-obvious ways.

## Test/build signals
- The file includes dedicated selftests guarded by `CHECKING_P` and exported via `opts_cc_tests`.
- `test_get_option_url_suffix` validates documentation URL mapping for warning and language-specific options.
- `test_enum_sets` validates generated enum/EnumSet/EnumBitSet metadata invariants across `cl_options` and `cl_enums`.
- Build/configuration signals are explicit in conditional code for `ENABLE_LTO`, `HAVE_LTO_PLUGIN`, `ACCEL_COMPILER`, `INSN_SCHEDULING`, and debug-format macros, indicating that feature coverage depends on the configured compiler build.
