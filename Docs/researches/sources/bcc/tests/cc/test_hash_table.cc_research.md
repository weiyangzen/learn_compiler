# Research: sources/bcc/tests/cc/test_hash_table.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/test_hash_table.cc`
- Purpose: typed C++ coverage for hash and percpu-hash maps.
- Important symbols/config: uses `BPF_TABLE("hash", ...)`, `BPF_PERCPU_HASH`, `get_hash_table`, `get_percpu_hash_table`, `update_value`, `remove_value`, `get_table_offline`, `clear_table_non_atomic`.
- Dependencies: `BPF.h`, Catch2, kernel `>=4.6` for percpu tests.
- Integration role: validates typed key/value marshalling, type mismatch detection, full-table walking, and percpu vector layout.
- Risks/study notes: assumes returned offline entries preserve enough structure for direct assertions; order is not semantically important except where indexed by loop assumptions.
