# Research: sources/bpf-next/drivers/dma-buf/sync_debug.h

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma-buf/sync_debug.h`
- Purpose: shared internal header for the sw-sync/debug subsystem; defines `struct sync_timeline`, `struct sync_pt`, helper `dma_fence_parent()`, and the exported `sw_sync_debugfs_fops`.
- Dependencies/integration: ties together `dma_fence`, lists, rbtrees, spinlocks, `sync_file`, and UAPI `sync_file.h`; this is the ABI between `sw_sync.c`, `sync_debug.c`, and `sync_trace.h`. Risks/study notes: `dma_fence_parent()` depends on `extern_lock` pointing at `sync_timeline.lock`, and `value` is stored as `int` even though the design describes a 32-bit counter.
