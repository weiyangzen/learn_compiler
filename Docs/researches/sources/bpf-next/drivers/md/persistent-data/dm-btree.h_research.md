# Research: sources/bpf-next/drivers/md/persistent-data/dm-btree.h

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-btree.h`
- Purpose: public btree API and data/value semantics for persistent DM metadata.
- Important symbols/configuration: disk-format annotations macros, `struct dm_btree_value_type`, `struct dm_btree_info`, CRUD APIs, range remove, key-finding APIs, and `struct dm_btree_cursor`.
- Dependencies: built directly on `dm-block-manager.h`; callers also need a transaction manager instance.
- Integration role: generic reusable persistent B+ tree abstraction for arbitrary leaf value sizes, with explicit reference-count hooks for copy-on-write duplication/deletion.
- Risks: comments call out limitations: `walk()` and cursors are for single-level trees only. Callers must correctly manage little-endian on-disk values when inserting/overwriting.
- Study notes: `inc` is for duplicated existing values, not new insertions. That distinction matters for refcounted values stored in leaves.
