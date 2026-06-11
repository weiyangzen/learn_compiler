# Research: sources/bpf-next/fs/netfs/misc.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/misc.c`
Purpose: mixed utility code for folio queue buffer allocation/freeing, iterator reset, dirty/writeback cache pinning, folio invalidation/release, and request wake/wait helpers. Important symbols: `netfs_alloc_folioq_buffer()`, `netfs_free_folioq_buffer()`, `netfs_dirty_folio()`, `netfs_unpin_writeback()`, `netfs_clear_inode_writeback()`, `netfs_invalidate_folio()`, `netfs_release_folio()`, and the collector/wait machinery (`netfs_wake_collector()`, `netfs_wait_for_*`). Dependencies/integration: sits between VFS folio lifecycle, FS-Cache cookie pinning, and request/subrequest collection workers. Risks: deprecated `PG_private_2` handling is still present, and several helpers manipulate folio private/group state with subtle dirty/uptodate/zero-point invariants.
