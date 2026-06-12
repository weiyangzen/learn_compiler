# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/analyzer_gil_plugin.cc

## Purpose
Implements a proof-of-concept analyzer state machine that tracks whether the CPython Global Interpreter Lock is held and warns on PyObject use after release.

## Important APIs/Data Structures
- Analyzer/plugin classes: `gil_state_machine`, `gil_diagnostic`, `double_save_thread`, `fncall_without_gil`, `pyobject_usage_without_gil`, `gil_analyzer_events_subscriber`.
- Types/classes: `cb_data`, `plugin_name_args`, `plugin_gcc_version`, `gil_state_machine`, `gil_diagnostic`, `double_save_thread`, `fncall_without_gil`, `pyobject_usage_without_gil`.
- Key callable symbols: `type_based_on_pyobject_p`, `id_equal`, `gil_state_machine`, `fixup_location`, `describe_state_change`, `gil_diagnostic`, `double_save_thread`, `emit`, `describe_final_event`, `fncall_without_gil`.
- Relevant macros/directives: `INCLUDE_LIST`, `INCLUDE_MEMORY`, `INCLUDE_STRING`, `INCLUDE_VECTOR`.
- `gil_state_machine` tracks a global GIL-held/GIL-released state and emits `pending_diagnostic` subclasses when PyObject usage escapes the lock.

## Control Flow
The analyzer subscriber registers a global state machine. Each statement either transitions the GIL state on save/restore calls or walks operands/call arguments to warn when `PyObject` values are used after the GIL has been released.

## Dependencies
- Source-level dependencies: `#include "gcc-plugin.h"`, `#include "config.h"`, `#include "system.h"`, `#include "coretypes.h"`, `#include "diagnostic.h"`, `#include "tree.h"`, `#include "gimple.h"`, `#include "gimple-iterator.h"`.
- Key harness options: `-g`.

## Integration Points
- Integration point: GCC plugin loading plus the analyzer event channel or pass manager, depending on the file.

## Risks
- These plugins depend on GCC internal APIs and analyzer internals, so refactors in region models, event channels, or pass names can invalidate the test quickly.

## Test/Build Signals
- Harness mode: `compile`.
