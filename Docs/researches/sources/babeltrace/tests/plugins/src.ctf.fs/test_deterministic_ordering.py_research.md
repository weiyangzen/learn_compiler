# Research: sources/babeltrace/tests/plugins/src.ctf.fs/test_deterministic_ordering.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.fs/test_deterministic_ordering.py`
- Purpose/key symbols: Tests deterministic packet-copy selection when multiple input paths provide identical trace UUIDs with conflicting packet quality.
- Dependencies/integration: Uses `src.ctf.fs` with explicit `inputs` ordering and either dummy sink or `sink.text.details` output comparison.
- Risks/study notes: The critical assumption is implementation-specific lexicographic sorting of input paths; the tests explicitly document that and validate both error and success cases around corrupted-vs-clean packet copies.
