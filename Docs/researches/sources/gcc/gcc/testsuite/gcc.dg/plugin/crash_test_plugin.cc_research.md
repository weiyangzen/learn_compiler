# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/crash_test_plugin.cc

## Purpose
Builds a custom GIMPLE pass that intentionally crashes when it sees sentinel calls, so the diagnostics subsystem can be tested against ICEs and nested failures.

## Important APIs/Data Structures
- Analyzer/plugin classes: `pass_crash_test`, `pass_test_groups`.
- Types/classes: `plugin_name_args`, `plugin_gcc_version`, `register_pass_info`, `plugin_argument`, `pass_crash_test`, `pass_test_groups`.
- Key callable symbols: `pass_crash_test`, `check_for_named_call`, `internal_error`, `plugin_init`, `register_callback`.
- `pass_crash_test` is a custom GIMPLE pass that scans for sentinel call names and then either calls `internal_error` or writes through a null pointer.

## Control Flow
The custom pass is inserted after `*warn_function_noreturn`. It walks every basic block and statement, looks for calls named `inject_ice` or `inject_write_through_null`, optionally opens a nested diagnostic context, and then deliberately crashes.

## Dependencies
- Source-level dependencies: `#include "gcc-plugin.h"`, `#include "config.h"`, `#include "system.h"`, `#include "coretypes.h"`, `#include "tm.h"`, `#include "tree.h"`, `#include "stringpool.h"`, `#include "toplev.h"`.
- Key harness options: `-O`.

## Integration Points
- Integration point: GCC plugin loading plus the analyzer event channel or pass manager, depending on the file.

## Risks
- These plugins depend on GCC internal APIs and analyzer internals, so refactors in region models, event channels, or pass names can invalidate the test quickly.

## Test/Build Signals
- Harness mode: `compile`.
