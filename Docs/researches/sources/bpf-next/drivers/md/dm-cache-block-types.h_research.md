# Research: sources/bpf-next/drivers/md/dm-cache-block-types.h

Source group: `group-002076-c6c69b3946d0`
Grouped report: `Docs/researches/groups/group-002076-c6c69b3946d0_research.md`

## `sources/bpf-next/drivers/md/dm-cache-block-types.h`
- Purpose: introduces strongly typed block-id wrappers for origin, cache, and discard address spaces.
- Important symbols/configuration: `dm_oblock_t`, `dm_cblock_t`, `dm_dblock_t` are `__bitwise` typedefs plus conversion helpers `to_*()` / `from_*()`.
- Dependencies: `persistent-data/dm-block-manager.h` for `dm_block_t`.
- Integration role: sparse-visible type separation reduces accidental mixing of origin blocks, cache blocks, and discard-bitset indexes across metadata/policy code.
- Risks: safety depends on disciplined use; `__force` casts in helpers mean callers can still subvert type separation if they bypass the helpers.
- Study notes: `dm_cblock_t` is only 32-bit, unlike `dm_oblock_t`/`dm_dblock_t`, which matters for cache-size limits and on-disk packing.
