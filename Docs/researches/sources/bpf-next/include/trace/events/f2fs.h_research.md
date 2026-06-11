# Research: sources/bpf-next/include/trace/events/f2fs.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/f2fs.h`
- Purpose: tracepoint catalog for F2FS covering inode/file ops, truncate paths, mapping, GC, checkpointing, BIO submission, extent trees, compression, shutdown, IO statistics, and lock-latency instrumentation.
- Important symbols/config: `TRACE_SYSTEM f2fs`; extensive `TRACE_DEFINE_ENUM` coverage for segment/data/GC/checkpoint/compression states; helper renderers like `show_block_type`, `show_cpreason`, `show_extent_type`, `show_lock_name`; reusable event classes for inode, folio, BIO, discard, mmap, compression, dirty-inode sync.
- Dependencies/integration: includes `uapi/linux/f2fs.h` and uses many F2FS-private objects/macros (`F2FS_I`, `F2FS_SB`, `f2fs_io_info`, `victim_sel_policy`, `extent_info`). It exposes both VFS-facing behavior and internal policy/state transitions to tracing users.
- Risks/study notes: conditional sections like `CONFIG_F2FS_IOSTAT` change trace surface; some events depend on `folio->mapping` or `ei` being valid and use conditional trace generation to guard that; stringified checkpoint/GC reasons must match evolving enums. Study along subsystems: namespace/inode ops, writeback/IO, GC/checkpoint, extent cache, compression, observability extras.
