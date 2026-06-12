# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/start_unit_plugin.cc

## Purpose
This plugin tests `PLUGIN_START_UNIT` timing by creating an artificial global integer variable once frontend initialization has completed. It then validates the created node during `PLUGIN_FINISH_UNIT`.

## Important APIs/Data Structures
The central data item is `fake_var`, a global `tree`. `start_unit_callback` registers a GGC root table for `fake_var`, checks `integer_type_node`, and uses `build_decl` plus `get_identifier` to create an artificial public `VAR_DECL`. `finish_unit_callback` checks that `fake_var` exists, is a `VAR_DECL`, has `INTEGER_TYPE`, and is marked artificial. `register_callback` is used for `PLUGIN_START_UNIT`, `PLUGIN_FINISH_UNIT`, and `PLUGIN_REGISTER_GGC_ROOTS`.

## Control Flow
`plugin_init` registers both start- and finish-unit callbacks. At start-unit time, the plugin registers a GC root and creates `_fake_var_` if integer types are already initialized. At finish-unit time, it validates the constructed node and prints a short error message if any property is wrong.

## Dependencies
The plugin depends on GCC tree construction APIs, garbage-collection root registration, and plugin callback infrastructure. It includes many core middle-end headers but uses only a small subset of their functionality directly.

## Integration Points
This plugin pairs with `start_unit-test-1.c` to validate frontend lifecycle guarantees. It is specifically checking that fundamental type nodes are available by `PLUGIN_START_UNIT` and remain valid through `PLUGIN_FINISH_UNIT` when rooted.

## Risks
The plugin prints failures to stdout rather than using GCC diagnostics, which is simple but less integrated. It also omits version checking, increasing coupling to the compiler’s internal callback and GC-root APIs.

## Test/Build Signals
Success is no output. Any printed message such as `fake_var not created` or `fake_var not INTEGER_TYPE` signals incorrect callback timing or node construction/retention.

