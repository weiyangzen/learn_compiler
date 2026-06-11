# Research: sources/babeltrace/tests/plugins/sink.ctf.fs/test_create_lttng_index.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/sink.ctf.fs/test_create_lttng_index.py`
- Purpose/key symbols: Detailed tests for `create-lttng-index` behavior and on-disk `.idx` layout. Key pieces are `_parse_index_file()`, `_IdxHeader`, `_IdxEntry`, synthetic `_Src`, `_convert()`, and mode tests for `always`/`auto`/`never`.
- Dependencies/integration: Uses `struct` to parse the binary index format, `sink.ctf.fs` for writing, `src.ctf.fs`/`btu.tcmi_events()` for read-back, and trace environment `tracer_name` to trigger LTTng auto-detection.
- Risks/study notes: Strong ABI coverage: magic, version, entry size, per-packet contiguity, bit/byte conversions, synthetic single-packet indexing for non-packetized streams, and fallback behavior when the index is corrupted.
