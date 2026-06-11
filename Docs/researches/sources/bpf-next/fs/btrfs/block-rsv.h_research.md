# Research: sources/bpf-next/fs/btrfs/block-rsv.h

Source group: `group-003530-9531e93efc50`
Grouped report: `Docs/researches/groups/group-003530-9531e93efc50_research.md`

## `sources/bpf-next/fs/btrfs/block-rsv.h`
- Purpose: public definitions for block-reserve types and helpers shared by inode, transaction, and tree-update code.
- Important symbols: `enum btrfs_rsv_type` names reserve classes (`GLOBAL`, `DELALLOC`, `TRANS`, `CHUNK`, `REMAP`, `DELREFS`, `TREELOG`, `TEMP`, etc.); `struct btrfs_block_rsv` stores `size`, `reserved`, owning `space_info`, `full`, `failfast`, type, and qgroup-specific reservation state.
- Helper API: constructors/init (`btrfs_init_block_rsv()`, `btrfs_init_metadata_block_rsv()`, `btrfs_alloc_block_rsv()`), accounting ops (`add`, `refill`, `migrate`, `use`, `release`), global reserve lifecycle, and fast helpers like `btrfs_unuse_block_rsv()`, `btrfs_block_rsv_full()`, `btrfs_block_rsv_reserved()`, `btrfs_block_rsv_size()`.
- Dependencies: only basic kernel types/locking plus forward declarations, so this is a low-level interface header used broadly.
- Integration role: it formalizes metadata budgeting as a first-class subsystem; `btrfs_inode` embeds one reserve, roots point at one, and transaction code switches among them.
- Main risks: some helpers are intentionally weakly synchronized (`btrfs_block_rsv_full()` uses `data_race()`); others take the lock to avoid KCSAN noise. Callers need to know whether stale reads are acceptable.
- Study notes: map `enum btrfs_rsv_type` to `btrfs_init_root_block_rsv()` in `block-rsv.c`; that is the easiest way to understand which tree operations spend from which reserve.
