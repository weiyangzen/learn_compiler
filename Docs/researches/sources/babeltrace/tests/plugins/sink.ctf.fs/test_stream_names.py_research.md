# Research: sources/babeltrace/tests/plugins/sink.ctf.fs/test_stream_names.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/sink.ctf.fs/test_stream_names.py`
- Purpose/key symbols: Confirms output stream file naming and deduplication. `_MsgIter` creates three streams, including duplicates and one named `metadata`.
- Dependencies/integration: Converts with `sink.ctf.fs` and inspects filesystem outputs plus read-back via `btu.tcmi_events()`.
- Risks/study notes: Important filesystem-safety behavior: stream data files must not collide with each other or with the reserved metadata filename.
