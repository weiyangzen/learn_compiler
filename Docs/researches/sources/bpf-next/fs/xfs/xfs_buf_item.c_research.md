# Research: sources/bpf-next/fs/xfs/xfs_buf_item.c

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_buf_item.c`
- Purpose: implements the in-core XFS buffer log item lifecycle: allocation, dirty-range tracking, log vector sizing/formatting, pin/unpin, AIL interaction, and teardown for `struct xfs_buf_log_item`.
- Important symbols: `xfs_buf_item_init`, `xfs_buf_item_log`, `xfs_buf_item_dirty_format`, `xfs_buf_item_release`, `xfs_buf_item_unpin`, `xfs_buf_item_done`, and the `xfs_item_ops xfs_buf_item_ops` vtable. Dirty state is tracked per-segment via `blf_data_map`; compound/discontiguous buffers use `bli_format_count` and `bli_formats`.
- Dependencies/configuration: tightly coupled to XFS log formatting (`xlog_format_buf`, `xfs_buf_log_format`), AIL/log state (`xfs_trans_ail_delete`, `xlog_is_shutdown`), buffer refs/locks (`xfs_buf_hold/rele/relse/lock`), and verifier/debug paths (`DEBUG_EXPENSIVE`, tracepoints, asserts).
- Integration role: bridges buffer cache state to journal state. `xfs_buf_item_size` and `xfs_buf_item_format` serialize only dirty chunks; `xfs_buf_item_committed` preserves old LSN semantics for inode-allocation buffers; stale buffers log cancel records instead of payload.
- Risks: correctness depends on subtle refcount/pin ordering, especially stale/unpin/shutdown paths. Segment-relative logging in `xfs_buf_item_log` and bitmap sizing in `xfs_buf_item_init` are easy places for off-by-one or overflow bugs. Ordered/stale/inode-buffer flag combinations are heavily asserted because recovery semantics differ.
