# Research: sources/babeltrace/tests/plugins/sink.ctf.fs/test_assume_single_trace.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/sink.ctf.fs/test_assume_single_trace.py`
- Purpose/key symbols: Verifies `assume-single-trace=True` output layout. `_MySrc` emits a single trace/stream/event, and the fixture converts it once for multiple assertions.
- Dependencies/integration: Uses Python source components, `sink.ctf.fs`, and `btu.tcmi_events()` for read-back.
- Risks/study notes: The main contract is directory shape: direct `metadata` plus stream file at the target path, not a nested per-trace directory.
