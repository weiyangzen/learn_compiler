# Research: sources/bpf-next/drivers/md/persistent-data/dm-array.h

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-array.h`
- Purpose: public interface and usage contract for persistent arrays.
- Important symbols/configuration: `struct dm_array_info`, `value_fn`, `struct dm_array_cursor`, and APIs for empty/new/resize/get/set/walk/cursor iteration.
- Dependencies: built on `dm-btree.h`; callers provide a `dm_transaction_manager` and a `dm_btree_value_type` describing element semantics.
- Integration role: exposes a simpler indexed abstraction over the lower-level btree while preserving immutable transactional updates.
- Risks: array length is not stored accessibly in the structure; callers must persist size separately. All values are on-disk little-endian payloads, and update APIs expect blessed disk-format data.
- Study notes: the header documents intended lifecycle well. Cursor APIs are for efficient ordered scans, especially when coordinating parallel structures.
