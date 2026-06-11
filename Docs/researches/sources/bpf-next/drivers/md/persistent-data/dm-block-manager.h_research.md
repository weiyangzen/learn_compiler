# Research: sources/bpf-next/drivers/md/persistent-data/dm-block-manager.h

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-block-manager.h`
- Purpose: public block manager API and validator contract.
- Important symbols/configuration: `dm_block_t`, opaque `struct dm_block`, `struct dm_block_validator`, lock APIs, flush/prefetch, read-only mode, and checksum helper.
- Dependencies: callers must supply block devices and validators; the implementation hides bufio specifics.
- Integration role: this is the lowest exposed API in the persistent-data stack. Everything above it manipulates `dm_block` objects rather than raw bios.
- Risks: `dm_bm_write_lock_zero()` assumes the caller will fully initialize the block to avoid data leakage. Comments mention historical or adjacent APIs not present here (`dm_bm_unlock_move`, `flush_and_unlock`), so consumers should follow this header, not external recollection.
- Study notes: validator `check()` runs on first read of a block into cache; `prepare_for_write()` runs before writeback.
