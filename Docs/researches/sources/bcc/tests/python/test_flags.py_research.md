# Research: sources/bcc/tests/python/test_flags.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_flags.py`
- Purpose: tests map creation flags exposed through BCC table wrappers.
- Important symbols/configuration: `BPF_F_TABLE("lru_hash", ..., BPF_F_NO_COMMON_LRU)` and `BPF_F_TABLE("hash", ..., BPF_F_NO_PREALLOC)`; assertions on `t.flags`.
- Dependencies: `bcc.BPF`.
- Integration role: ensures macro-level map flag arguments survive through compilation and Python table metadata.
- Risks: assumes flag numeric values `2` and `1`; failures may come from ABI drift in exposed constants or wrapper behavior.
- Study notes: short but useful for understanding how nondefault map flags are plumbed through BCC macros.
