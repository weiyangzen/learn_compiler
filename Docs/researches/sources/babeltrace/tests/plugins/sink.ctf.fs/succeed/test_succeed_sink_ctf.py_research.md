# Research: sources/babeltrace/tests/plugins/sink.ctf.fs/succeed/test_succeed_sink_ctf.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/sink.ctf.fs/succeed/test_succeed_sink_ctf.py`
- Purpose/key symbols: End-to-end success tests for `sink.ctf.fs`, covering generated float/double traces plus existing metadata-variant traces, and both CTF 1.8 and 2 output.
- Dependencies/integration: Uses generator binaries when `is_generated` is true, then converts with `sink.ctf.fs`, then reads back with `sink.text.details` against expectation files.
- Risks/study notes: This validates round-trip readability and metadata emission, not raw binary layout. The parameter matrix shows which cases are generated vs. preexisting fixtures.
