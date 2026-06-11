# Research: sources/bpf-next/io_uring/sync.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/sync.c`
- Purpose: implements sync-style file ops: `sync_file_range`, `fsync`, and `fallocate`.
- Important symbols: `struct io_sync`, `io_sfr_prep()/io_sync_file_range()`, `io_fsync_prep()/io_fsync()`, `io_fallocate_prep()/io_fallocate()`.
- Dependencies/integration: uses VFS sync/allocation helpers and `fsnotify_modify()` after successful fallocate.
- Risks/study notes: all issue paths require blocking context and mark `REQ_F_FORCE_ASYNC`; prep validation is mostly SQE field sanity plus flag filtering for `IORING_FSYNC_DATASYNC`.
