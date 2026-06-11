# Research: sources/babeltrace/tests/plugins/src.ctf.fs/test_query_metadata_info.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.fs/test_query_metadata_info.py`
- Purpose/key symbols: Tests the `metadata-info` query object of `src.ctf.fs`, including wrong top-level param type, normal metadata text extraction, nonexistent path, and empty metadata failure.
- Dependencies/integration: Uses `bt2.QueryExecutor` directly against the `ctf` plugin’s `fs` source component class.
- Risks/study notes: CRLF normalization is explicitly handled before comparing expected metadata text, so the query result is treated as textual content rather than byte-for-byte metadata.
