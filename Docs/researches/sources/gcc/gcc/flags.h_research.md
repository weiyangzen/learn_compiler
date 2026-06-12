# Research: sources/gcc/gcc/flags.h

## Purpose
This header declares compiler-wide flag helper functions and exposes mutable flag state that is not represented solely by generated option variables. It provides debug-info query helpers, path utility declarations, fast-math state checks, target alignment flag state, ABI-version comparison, and a strict-overflow warning predicate.

## Important APIs/Data Structures
- `debug_type_names` maps `debug_info_type` enum values to names.
- Debug helpers include `debug_set_to_format`, `debug_set_count`, `debug_set_names`, and non-generator predicates such as `btf_debuginfo_p`, `btf_with_core_debuginfo_p`, `ctf_debuginfo_p`, `codeview_debuginfo_p`, `dwarf_debuginfo_p`, and `dwarf_based_debuginfo_p`.
- Utility declarations include `strip_off_ending` and `base_of_path`.
- Fast-math checks are exposed through `fast_math_flags_set_p` and `fast_math_flags_struct_set_p`.
- `final_insns_dump_p` marks whether output is currently going to the final instruction dump.
- `target_flag_state` stores `align_flags` for loops, jumps, labels, and functions.
- `default_target_flag_state`, optionally `this_target_flag_state`, and macros `align_loops`, `align_jumps`, `align_labels`, and `align_functions` provide target-specific access.
- Macros `abi_version_at_least` and `issue_strict_overflow_warning` encapsulate common flag tests.

## Control Flow
The header has no direct runtime control flow, but its macros expand into flag-dependent branches in callers. `this_target_flag_state` either points at switchable target state or aliases the default state, so alignment macro reads transparently route to the active target configuration. `abi_version_at_least` treats `flag_abi_version == 0` as latest/current behavior, otherwise requiring the selected ABI version to be at least the requested value.

## Dependencies
- Excluded for `IN_LIBGCC2`, `IN_TARGET_LIBS`, and `IN_RTS`.
- Uses `debug_info_type` values defined in `flag-types.h`.
- Refers to compiler option structures `gcc_options` and `cl_optimization`, global option state such as `global_options`, `flag_abi_version`, and `warn_strict_overflow`, and alignment type `align_flags`.
- Some declarations are hidden under `!GENERATOR_FILE` because generator programs should not depend on full compiler debug-info query implementations.

## Integration Points
- Used by middle-end, back-end, diagnostic, and debug output code that needs normalized flag queries instead of inspecting raw option bits.
- `target_flag_state` is part of the switchable-target model; target code reads alignment settings through the macros rather than hard-coded globals.
- Debug-info predicates abstract the selected output formats, allowing consumers to ask for DWARF-based, BTF, CTF, CodeView, or DWARF behavior.
- `fast_math_flags_*` functions support passes that need to know whether the effective option set matches `-ffast-math`.

## Risks
- Macro access to globals can hide dependencies; callers may observe different alignment state when `SWITCHABLE_TARGET` is enabled.
- `dwarf_debuginfo_p` defaults to `&global_options`, so callers that need non-global option analysis must pass an explicit `gcc_options`.
- Debug format masks must stay consistent with `flag-types.h`; mismatched enum and bit handling would lead to wrong debug output decisions.
- `issue_strict_overflow_warning` depends on warning-level ordering, so changing warning enum semantics would affect diagnostics.

## Test/Build Signals
- Compile-time signals include generator builds, target-library builds, and switchable-target builds, because each guard changes the visible declarations.
- Debug format option tests should validate `debug_set_count`, `debug_set_names`, and format predicates for single and combined outputs.
- Target alignment option tests should verify that `-falign-*` settings reach the active `target_flag_state`.
- Optimization tests using `-ffast-math` and strict-overflow warning levels exercise the helper predicates indirectly.
