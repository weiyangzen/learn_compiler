# Research: sources/bpf-next/fs/nfs/write.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs/write.c`
- Purpose: Main NFS client writeback, commit, and dirty-page request engine. It tracks per-folio `nfs_page` requests, batches them into WRITE/COMMIT RPCs, and maintains page/inode cache coherency.
- Important symbols/configuration: `nfs_writepages`, `nfs_update_folio`, `nfs_wb_folio`, `nfs_commit_inode`, `nfs_pageio_init_write`, and `nfs_init_commit` are the main entry points; `nfs_async_write_completion_ops` and `nfs_commit_ops` drive RPC completion; slab+mempool caches (`nfs_wdata_cachep`, `nfs_commit_mempool`, etc.) back write/commit headers; `nfs_congestion_kb` gates congestion behavior.
- Dependencies/integration: Integrates with pagecache folios, writeback control, pNFS layout drivers, fscache, localio commit fast paths, lock contexts, RPC transport priority, and protocol callbacks (`write_setup`, `write_done`, `commit_setup`, `commit_done`).
- Risks/study notes: This is the densest state machine in the subset. Key subtleties are page-group joining and subrequest destruction, short-write retry rules, stable-vs-unstable commit transitions, request ownership/lockowner compatibility, and inode/page-private lifetime. Many bugs here would be latent races rather than simple return-code issues.
