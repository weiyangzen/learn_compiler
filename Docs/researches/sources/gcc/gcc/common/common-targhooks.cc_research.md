# Research: sources/gcc/gcc/common/common-targhooks.cc

## Purpose
This source file provides the default implementations for the common target hooks declared in `common-target.def`. Targets inherit these behaviors unless they override the corresponding hook macro before constructing `targetm_common`.

## Important APIs/Data Structures
The main functions are `default_except_unwind_info`, `dwarf2_except_unwind_info`, `sjlj_except_unwind_info`, `default_target_handle_option`, `default_get_valid_option_values`, and `default_compute_multilib`. It also exports `empty_optimization_table`, the sentinel default option table.

## Control Flow
`default_except_unwind_info` checks configure-time exception settings and prefers configured SJLJ, otherwise uses DWARF2 when enabled, otherwise falls back to SJLJ. `dwarf2_except_unwind_info` and `sjlj_except_unwind_info` force one policy each. The remaining hooks are minimal pass-through behavior: accept options, return no completion values, expose no optimization overrides, and leave multilib selection unchanged.

## Dependencies
The file depends on `tm.h`, `opts.h`, and the shared target-hook declarations in `common-target.h` and `common-targhooks.h`. It also relies on configuration macros such as `CONFIG_SJLJ_EXCEPTIONS` and `DWARF2_UNWIND_INFO`.

## Integration Points
These functions back the defaults named in `common-target.def`. Targets that do not define replacements inherit these semantics automatically through `TARGETM_COMMON_INITIALIZER`.

## Risks
Because this is the fallback path for many architectures, a change here has broad blast radius. Exception-handling defaults are especially sensitive because they affect runtime ABI and unwind-table generation.

## Test/Build Signals
The file's main signals are successful linkage of default hook symbols and correct behavior in cross-target option parsing, unwind selection, and multilib fallback scenarios. `empty_optimization_table` also acts as a sentinel contract for build-time consumers.
