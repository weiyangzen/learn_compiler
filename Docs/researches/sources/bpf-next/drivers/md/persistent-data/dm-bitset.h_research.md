# Research: sources/bpf-next/drivers/md/persistent-data/dm-bitset.h

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-bitset.h`
- Purpose: API contract for the disk bitset wrapper.
- Important symbols/configuration: `struct dm_disk_bitset`, `bit_value_fn`, `struct dm_bitset_cursor`, and the note that callers must track bitset size separately.
- Dependencies: directly layered on `dm-array.h`.
- Integration role: packages a reusable bitset primitive for DM metadata users that need persistent boolean state with transactional copy-on-write semantics.
- Risks: API shape exposes cache side effects: `test_bit` also returns `new_root`. Misusing cursors without flushing pending updates can yield stale iteration.
- Study notes: unlike `dm_array_info`, `dm_disk_bitset` contains instance state and should not be shared across unrelated bitsets.
