# Research: sources/bpf-next/fs/nilfs2/recovery.c

Source group: `group-003624-7d8232d13751`
Grouped report: `Docs/researches/groups/group-003624-7d8232d13751_research.md`

## `sources/bpf-next/fs/nilfs2/recovery.c`
- Purpose: implements mount-time recovery by locating the latest valid super root and optionally roll-forwarding orphaned partial segments.
- Important symbols: segment validation error enum; `nilfs_read_super_root_block`, `nilfs_search_super_root`, `nilfs_salvage_orphan_logs`, `nilfs_do_roll_forward`; temporary list nodes `nilfs_recovery_block` and `nilfs_segment_entry`.
- Recovery flow: read summary headers, verify magic/sequence/checksums, scan dsync logs for data blocks, replay them into regular files with `block_write_begin`/`block_write_end`, then prepare new segments and write a recovery segment.
- Dependencies: segment layout helpers from `segment.h`, segment usage management from `sufile.h`, page/data write helpers from `nilfs.h` and `page.h`, and raw block I/O via buffer heads.
- Integration role: bridges on-disk log structures and live inode/page-cache state during mount or crash recovery.
- Risks: checksum coverage and `ss_nblocks` bounds are the main protection against malformed logs; roll-forward keeps partially recovered state in ordinary dirty inode lists and needs `nilfs_abort_roll_forward()` cleanup if later steps fail.
- Study notes: dsync recovery only replays data blocks described by `nilfs_binfo_v`; the code explicitly distinguishes full super-root checkpoints from partial logs.
