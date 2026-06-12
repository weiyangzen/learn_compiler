# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/finish_unit_plugin.cc

## Purpose
- Tests whether a plugin can safely create a synthetic static ctor/dtor entry during `PLUGIN_FINISH_UNIT`.
- The implementation is intentionally tiny so the test isolates callback timing rather than analysis logic.

## Important APIs/Data Structures
- The key API is `cgraph_build_static_cdtor`, called from `finish_unit_callback`.
- The only registered callback is `PLUGIN_FINISH_UNIT`.

## Control Flow
- `plugin_init` registers `finish_unit_callback` under the plugin name `finish_unit`.
- When a translation unit finishes compiling, the callback inserts a synthetic initialization node into the call graph.

## Dependencies
- Depends on GCC callgraph internals and the finish-unit plugin event.
- Unlike most plugins here, it does not perform `plugin_default_version_check` or register a pass.

## Integration Points
- Direct producer for the workload file `finish_unit-test-1.c`.
- This is an event-timing regression test rather than a diagnostics test.

## Risks
- Skipping version checks makes the plugin smaller but less defensive.
- There is no explicit output, so regressions are mostly detected as crashes or compile failures.

## Test/Build Signals
- Uses `PLUGIN_FINISH_UNIT` directly.
- Success is inferred from clean compilation of the harness with the plugin loaded.
