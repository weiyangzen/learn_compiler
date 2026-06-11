# Research: sources/babeltrace/tests/lib/test-remove-destruction-listener-in-destruction-listener.cpp

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/lib/test-remove-destruction-listener-in-destruction-listener.cpp`
- Purpose/key symbols: Regression test for removing destruction listeners from within another destruction listener on the same trace class or trace. Uses static `ListenerData` blocks and a `RunIn` subclass to set listeners up.
- Dependencies/integration: Directly exercises C destruction-listener APIs for `bt_trace_class` and `bt_trace`, but creation/lifetime are orchestrated through the `RunIn` harness.
- Risks/study notes: Covers three tricky cases: removing self, removing an already-called listener, and removing a not-yet-called listener. Expected result is that the removed future listener (`*Data5`) never runs.
