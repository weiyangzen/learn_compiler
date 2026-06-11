# Research: sources/bpf-next/fs/ext4/fast_commit.c

Source group: `group-003570-09e68ec79afb`
Grouped report: `Docs/researches/groups/group-003570-09e68ec79afb_research.md`

## `sources/bpf-next/fs/ext4/fast_commit.c`
- Purpose: implements ext4 fast commit tracking, on-disk TLV log emission, commit orchestration, cleanup, and replay. It is the core of the “delta journal” path used instead of full JBD2 commits when operations stay within supported cases.
- Important symbols/configuration: `ext4_fc_disabled`, `ext4_fc_eligible`, `ext4_fc_mark_ineligible`, `ext4_fc_track_*`, `ext4_fc_commit`, `ext4_fc_cleanup`, `ext4_fc_replay`; mount/feature gates include `JOURNAL_FAST_COMMIT`, `EXT4_MF_FC_INELIGIBLE`, and `EXT4_FC_REPLAY`. Per-inode state bits `EXT4_STATE_FC_FLUSHING_DATA` and `EXT4_STATE_FC_COMMITTING` are central to concurrency control.
- Dependencies: tightly coupled to JBD2 fast-commit helpers (`jbd2_fc_*`, `jbd2_complete_transaction`, journal update locking), inode/block mapping (`ext4_map_blocks`, extents helpers), allocation state (`mballoc`), and tracepoints. It also depends on the wire-format definitions from `fast_commit.h`.
- Integration role: tracks directory entry deltas, inode metadata, and data-range changes during normal mutating operations; `fsync` later drives `ext4_fc_commit`. Recovery uses scan + replay passes to validate CRC/tails, record excluded regions, and reconstruct inodes, dirents, and extents.
- Risks: correctness depends on subtle lock ordering (`s_fc_lock` before `i_fc_lock`), wakeup/barrier pairing, and replay idempotence. Unsupported operations mark the fs ineligible, but missed ineligibility cases would be dangerous. Replay directly mutates on-disk metadata and block bitmaps, so malformed TLVs, bad lengths, or mapping changes are high-risk paths.
- Study notes: the file’s opening comment is the best map of semantics. The critical flow is `ext4_fc_track_template` -> queueing -> `ext4_fc_perform_commit` -> `ext4_fc_cleanup`, with replay split between `ext4_fc_replay_scan` and `ext4_fc_replay`.
