# Research: sources/babeltrace/tests/lib/test-plugin-init-fail.cpp

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/lib/test-plugin-init-fail.cpp`
- Purpose/key symbols: Confirms `bt2::findAllPluginsFromDir()` behavior when a plugin load/init fails, both in fail-fast and ignore-load-error modes.
- Dependencies/integration: Depends on plugin-loading wrappers, `bt_current_thread_take_error()`, and inspection of the error cause stack through `bt_error_*` plus `bt2c::CStringView`.
- Risks/study notes: The first test asserts the leaf cause message originates from the plugin’s init function, so error-cause ordering matters. This is a narrow but important contract for diagnostics.
