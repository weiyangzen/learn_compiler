# Research: sources/bpf-next/fs/xfs/xfs_aops.c

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/xfs_aops.c`
- Purpose: XFS address-space operations, including buffered writeback, DAX writeback, iomap-based reads, ioend completion, zoned-device write handling, swap activation, and append size updates.
- Important symbols: `xfs_setfilesize`; `xfs_end_io`/`xfs_end_bio`/`xfs_end_ioend_write`; cached mapping validation via `xfs_imap_valid`; block mapping/allocation via `xfs_map_blocks`; zoned variants `xfs_zoned_*`; operation tables `xfs_address_space_operations` and `xfs_dax_aops`.
- Dependencies: iomap, dax, reflink/COW helpers, unwritten extent conversion, zone allocation APIs, inodegc flush, bio integrity helpers.
- Integration role: central VM/VFS glue for XFS file data I/O paths.
- Risks: correctness depends on fork sequence numbers (`if_seq`) to invalidate stale mappings; writeback error paths must punch stale delalloc/COW state; async completion paths split between immediate completion and workqueue completion depending on transaction needs; zoned and reflink cases have separate semantics.
- Study notes: read `xfs_map_blocks` carefully: it is the core buffered-write mapping state machine, handling COW precedence, delalloc conversion, hole detection, and retry on COW races.
