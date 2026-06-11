# Research: sources/babeltrace/tests/plugins/sink.text.details/test_succeed_details.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/sink.text.details/test_succeed_details.py`
- Purpose/key symbols: Parametrized golden-output tests for `sink.text.details` across option combinations, CTF versions, and MIP versions. `_find_expect_file()` resolves the most specific expectation file available.
- Dependencies/integration: Uses auto source component specs on sample traces and normalizes stream names away because `src.ctf.fs` embeds absolute paths.
- Risks/study notes: Good map of supported rendering toggles (`compact`, `with-data`, `with-metadata`, `with-time`, etc.). The test matrix explicitly excludes invalid CTF2/MIP0 combinations.
