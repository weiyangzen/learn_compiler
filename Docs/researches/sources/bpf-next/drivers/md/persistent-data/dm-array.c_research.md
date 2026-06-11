# Research: sources/bpf-next/drivers/md/persistent-data/dm-array.c

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-array.c`
- Purpose: immutable persistent array abstraction implemented as a fully populated 1-level btree whose leaf values are block numbers of packed array blocks.
- Important symbols/configuration: `struct array_block`, `array_validator`, `dm_array_info_init()`, `dm_array_resize()`, `dm_array_new()`, `dm_array_get_value()`, `dm_array_set_value()`, `dm_array_walk()`, and cursor helpers. `calc_max_entries()` derives packing density from metadata block size and element size.
- Dependencies: uses `dm_btree_*` for indexing, `dm_tm_*` for block allocation/shadowing/refcounting, and `dm_btree_value_type` callbacks for value-level inc/dec/equality semantics.
- Integration role: sits above the generic btree and below higher-level helpers like `dm-bitset`; it provides copy-on-write array mutation while preserving transaction immutability.
- Risks: correctness relies on value-type callbacks being appropriate for on-disk values. `trim_ablock()` calls `vt->dec()` starting from `new_nr - 1`; callers must avoid impossible shrink-to-negative cases. Shadow/reinsert logic is subtle because block refcounts and btree overwrites interact.
- Study notes: resizing is the key algorithm here. Growth may extend a partial tail, add full blocks, then add a final partial block; shrink may drop whole blocks then trim the last block. `block_inc/block_dec` make the btree treat array-block references like refcounted values.
