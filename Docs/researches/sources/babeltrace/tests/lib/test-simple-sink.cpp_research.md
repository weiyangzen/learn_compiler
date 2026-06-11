# Research: sources/babeltrace/tests/lib/test-simple-sink.cpp

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/lib/test-simple-sink.cpp`
- Purpose/key symbols: Tests the C “simple sink component” API. Core symbols are `TestData`, `simpleSinkInitFunc`, `simpleSinkConsumeFunc`, `simpleSinkFiniFunc`, `DummySource`, and `SimpleSinkTestFixture`.
- Dependencies/integration: Builds a real graph with a user C++ source and a C-level simple sink added via `bt_graph_add_simple_sink_component()`, then drives it with `bt_graph_run_once()`.
- Risks/study notes: Maps init/consume status codes to graph status codes, verifies the auto-created input port is named `in`, and checks finalization happens only on component destruction (`_graph.reset()`), not just after `END`.
