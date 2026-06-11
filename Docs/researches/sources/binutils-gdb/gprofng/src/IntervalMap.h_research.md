# Research: sources/binutils-gdb/gprofng/src/IntervalMap.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/IntervalMap.h`
- Purpose: ordered interval-like map implemented as a sorted array of `Entry*` backed by chunked storage.
- Behavior:
  - `put()` binary-searches by exact key, replacing duplicates or inserting new entries in sorted order.
  - `get(key, rel)` supports relational lookups (`LT`, `LE`, `EQ`, `GE`, `GT`) by returning nearest neighbor values.
  - storage grows in `CHUNK_SIZE` blocks of 16384 entries.
- Dependencies: `Map`, `Vector`.
- Integration role: generic ordered lookup structure where predecessor/successor queries matter.
- Risks:
  - `put()` uses `delete chunks;` after allocating `Entry** new_chunks`; for array ownership this should likely be `delete[]`.
  - `remove()` is unimplemented and asserts.
  - despite the name, only keys are ordered; interval semantics come from nearest-neighbor lookup rather than explicit `[start,end)` ranges.
