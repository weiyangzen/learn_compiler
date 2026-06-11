# Research: sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_bt2_objects.hpp

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_bt2_objects.hpp`
Purpose: caches important Python module/type objects used by the native binding layer and defines init/exit helpers for that cache. Important symbols: globals like `py_mod_bt2`, `py_mod_bt2_exc_error_type`, and functions `bt_bt2_init_from_bt2()` and `bt_bt2_exit_handler()`. Dependencies/integration: uses the CPython C API to import `bt2` and pull exception classes (`_Error`, `_MemoryError`, `TryAgain`, `Stop`, `UnknownObject`) for later native-side exception creation/translation. Risks/study notes: exit handling is intentionally separate from library destruction because Python may already be finalized at process teardown; `bt_bt2_exit_handler()` notably decrefs several cached objects but the visible code does not decref `py_mod_bt2_exc_memory_error`.
