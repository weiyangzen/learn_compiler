# Research: sources/bpf-next/fs/ext4/orphan.c

Source group: `group-003574-ab1b04de7856`
Grouped report: `Docs/researches/groups/group-003574-ab1b04de7856_research.md`

## `sources/bpf-next/fs/ext4/orphan.c`
- Purpose: tracks unlinked/truncating inodes so crash recovery can finish truncate or deletion. Supports both legacy singly linked orphan list in the superblock and the newer orphan file feature.
- Key symbols: `ext4_orphan_add()` / `ext4_orphan_del()` manage membership; `ext4_orphan_file_add()` / `ext4_orphan_file_del()` place inode numbers into per-block orphan file slots and maintain free-entry counters; `ext4_orphan_cleanup()` replays outstanding work at mount.
- Dependencies: journal write access to superblock / inode / orphan-file blocks, quota initialization during recovery, inode state bits like `EXT4_STATE_ORPHAN_FILE`, and checksum support for orphan-file blocks via `ext4_orphan_file_block_trigger()` and `ext4_orphan_file_block_csum_verify()`.
- Integration role: called from unlink, truncate, tmpfile, mkdir/symlink failure cleanup, and recovery. It guarantees inodes that have lost links or are mid-truncate remain discoverable across crashes.
- Recovery flow: `ext4_orphan_cleanup()` first processes the on-disk linked list via `s_last_orphan`, then scans orphan-file blocks, `iget`s each inode, and either truncates linked inodes or drops unreferenced ones through `iput()`.
- Risks/study notes: mixed in-memory and on-disk bookkeeping is delicate; add/remove paths explicitly handle partial failure so memory lists do not diverge from disk state; orphan-file insertion uses optimistic slot reservation plus bounded looping to avoid livelock on corruption or heavy churn.
