# Research: sources/gcc/gcc/testsuite/g++.dg/plugin/selfassign.cc

## Purpose
This file is a GCC testsuite artifact for GCC plugin callback integration and plugin-facing APIs. It uses `selfassign.cc` to lock in a narrow regression scenario rather than provide reusable production logic. The harness advertises primary options `-O`.

## Important APIs/data structures
- Function or method bodies present: get_real_ref_rhs, get_non_ssa_expr, compare_and_warn, warn_self_assign, gimple_opt_pass, gate, and 4 more.
- Named classes/structs/enums/unions: plugin_name_args, plugin_gcc_version, register_pass_info, plugin_argument, pass_warn_self_assign.
- Direct includes that shape semantics: "gcc-plugin.h", "config.h", "system.h", "coretypes.h", "tm.h", "tree.h", and 19 more.

## Control flow
Top-level executable behavior is carried by get_real_ref_rhs, get_non_ssa_expr, compare_and_warn, warn_self_assign, gimple_opt_pass, gate, and 4 more. Control constructs exercised include 43 `if`, 15 `else`, 4 `for`, 2 `switch`, 16 `case`, 29 `return`.

## Dependencies
Direct include dependencies: "gcc-plugin.h", "config.h", "system.h", "coretypes.h", "tm.h", "tree.h", and 19 more. Plugin-facing GCC hooks touched: register_callback. Runtime or harness calls visible in the file: warning.

## Integration points
Primary compile/run options: -O. The file participates directly as a translation unit in the GCC testsuite, with success defined by compilation, diagnostics, assembly shape, or runtime behavior recorded in `dg-*` directives.

## Risks
The scenario depends on a specialized subsystem or target capability, which makes cross-target drift and environment-specific failures more likely.

## Test/build signals
Build/test signal summary: 389 lines, 12124 bytes, 1 `dg-options` markers, translation-unit style participation.
