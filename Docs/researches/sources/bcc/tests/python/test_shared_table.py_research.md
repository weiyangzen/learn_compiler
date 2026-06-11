# Research: sources/bcc/tests/python/test_shared_table.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_shared_table.py`
- Purpose: verifies that an externally referenced map stays usable after the consumer BPF object is closed.
- Important symbols/configuration: `BPF_TABLE_PUBLIC("array", ...)` in `b1` and `BPF_TABLE("extern", ...)` in `b2`; `with BPF(...) as b2`.
- Dependencies: `bcc.BPF`, `ctypes`.
- Integration role: tests shared-map lifetime and ownership semantics across BPF module instances.
- Risks: assumes extern references do not own or close the underlying map FD on module teardown.
- Study notes: this is the simplest example of BCC’s public/extern map linkage model.
