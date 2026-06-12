# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/dump_plugin.cc

## Purpose
- Tests dumpfile and optinfo formatting by emitting synthetic dump messages at selected call sites.
- Structured as a GIMPLE pass so it can inspect calls while respecting `dump_enabled_p()`.

## Important APIs/Data Structures
- Important APIs are `dump_enabled_p`, `dump_printf_loc`, `dump_symtab_node`, `dump_dec`, and `AUTO_DUMP_SCOPE`.
- `pass_test_dumping::execute` dispatches entirely on callee names such as `test_tree` or `test_scopes`.

## Control Flow
- `plugin_init` registers the pass after `ssa`.
- When dump output is enabled, the pass walks basic blocks, inspects call statements, and emits the matching dump format for each recognized helper name.

## Dependencies
- Depends on `optinfo.h`, GIMPLE iteration, and the callgraph interface for symbol-table dumping.
- Nested-scope output relies on `AUTO_DUMP_SCOPE` interacting with `-internals` mode.

## Integration Points
- Direct producer for `dump-1.c` and `dump-2.c`.
- The two harnesses differ only in the opt-info flag used to expose or hide nested dump scopes.

## Risks
- If `dump_enabled_p()` is false, the pass is silent, so harness configuration is critical.
- Call-name dispatch is intentionally simple but brittle if helper names change.

## Test/Build Signals
- Registered as a GIMPLE pass after `ssa` and guarded by `plugin_default_version_check`.
- Success is visible through dump messages for strings, trees, gimple, cgraph nodes, integers, and optional nested scopes.
