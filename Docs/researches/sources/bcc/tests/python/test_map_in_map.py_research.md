# Research: sources/bcc/tests/python/test_map_in_map.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_map_in_map.py`
- Purpose: exercises map-in-map support for hash-of-maps and array-of-maps, including custom outer keys.
- Important symbols/configuration: `BPF_HASH_OF_MAPS`, `BPF_ARRAY_OF_MAPS`; Python `CustomKey`; inner maps `ex1` / `ex2`; control map `cntl` selects active inner map.
- Dependencies: `bcc.BPF`, `ctypes`, `os`, kernel >= 4.11.
- Integration role: verifies that outer maps can store inner-map FDs and that eBPF code can resolve the selected inner map and mutate it through helper calls.
- Risks: runtime depends on attaching to `getuid`; uses Python `assert` instead of unittest assertions in places. Cleanup deletes hash-of-maps entries but not array-of-maps assignments.
- Study notes: demonstrates the BCC pattern where map-in-map manipulation from Python is done by storing `get_fd()` results.
