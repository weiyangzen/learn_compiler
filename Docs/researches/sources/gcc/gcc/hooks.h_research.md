# Research: sources/gcc/gcc/hooks.h

## Purpose
Declares GCC's catalog of generic hook functions that can be used as defaults in target-, language-, and host-specific hook tables.

## Important APIs/data structures
- Boolean hook declarations for many signatures, e.g. `hook_bool_void_false`, `hook_bool_mode_true`, `hook_bool_tree_tree_false`.
- Void hook declarations, e.g. `hook_void_void`, `hook_void_tree`, `hook_void_gcc_optionsp`.
- Integer and wide-int defaults such as `hook_int_rtx_0`, `hook_hwi_void_0`, `hook_uint_mode_0`.
- Pointer/null-returning hooks such as `hook_tree_void_null`, `hook_rtx_rtx_null`, `hook_constcharptr_void_null`.
- Specialized declarations: `default_can_output_mi_thunk_no_vcall`, `hook_optmode_mode_uhwi_none`, and string-slice helpers.

## Control flow
This header contains declarations only. The control-flow model is that hook tables select from these predefined implementations instead of requiring each subsystem to author trivial callback bodies.

## Dependencies
- Depends on many GCC core types being visible to includers: `machine_mode`, `rtx`, `tree`, `const_tree`, `gimple_stmt_iterator`, `widest_int`, `poly_uint64`, `opt_machine_mode`, `location_t`, and others.

## Integration points
- Included by hook-definition headers and any subsystem building hook tables.
- Pairs directly with `hooks.cc`.
- Used transitively by `hosthooks-def.h` and likely many target/language hook headers outside this file subset.

## Risks
- The header assumes including code has already made the referenced GCC types visible; include-order mistakes can break builds.
- Because hooks are named by signature rather than subsystem semantics, using the wrong declaration in an initializer is easy if the caller is not careful.

## Test/build signals
- No tests here.
- Strong build signal through broad declaration use across GCC; stale or mismatched signatures cause compile or link failures.
