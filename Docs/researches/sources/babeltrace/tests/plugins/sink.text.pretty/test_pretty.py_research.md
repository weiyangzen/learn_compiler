# Research: sources/babeltrace/tests/plugins/sink.text.pretty/test_pretty.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/sink.text.pretty/test_pretty.py`
- Purpose/key symbols: Two focused tests for `sink.text.pretty`: unconnected-port failure and pretty-printing of bit-array fields from a real CTF2 trace.
- Dependencies/integration: Uses direct `bt2.Graph()` setup for the configuration error path and `btu.convert()` for the success path.
- Risks/study notes: The first test locks down an error message on graph run with a disconnected sink input port. The second uses a golden file, so output formatting stability matters.
