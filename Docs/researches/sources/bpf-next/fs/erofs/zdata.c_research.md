# Research: sources/bpf-next/fs/erofs/zdata.c

Source group: `group-003564-fafe221e8bf8`
Grouped report: `Docs/researches/groups/group-003564-fafe221e8bf8_research.md`

## `sources/bpf-next/fs/erofs/zdata.c`
- **Purpose:** Main compressed-data read/decompression engine for EROFS: pcluster tracking, cache binding, I/O submission, decompression scheduling, readahead, and managed-cache shrink interactions.
- **Important symbols/config:** `struct z_erofs_pcluster`, `struct z_erofs_frontend`, `struct z_erofs_backend`, `z_erofs_init_super()`, `z_erofs_pcluster_begin/end()`, `z_erofs_submit_queue()`, `z_erofs_decompress_pcluster()`, `z_erofs_runqueue()`, `z_erofs_read_folio()`, `z_erofs_readahead()`, `z_erofs_aops`. Optional per-CPU kthread workers are gated by `CONFIG_EROFS_FS_PCPU_KTHREAD`; cache management hooks via `z_erofs_cache_aops`.
- **Dependencies:** Deeply tied to `zmap.c` mapping results, decompressor backends (`z_erofs_decomp[]`), pagepool helpers from `zutil.c`, xarray-managed pcluster cache, managed cache inode from `z_erofs_init_super()`, file/block/fscache bio submission helpers, and kernel workqueue/kthread/RCU primitives.
- **Integration role:** Converts logical compressed extents into physical bios and decompressed folio completion. It is the bridge between EROFS compressed extent metadata and the VFS address-space read path.
- **Risks:** Very concurrency-heavy: lockref lifetime, pcluster XArray races, RCU-delayed frees, mixed sync/async decompression, in-place I/O reuse, and managed-cache folio attachment/detachment. Error handling must preserve folio completion and page ownership across many fast/slow paths.
- **Study notes:** Split the file mentally into four subsystems: pcluster allocation/cache, worker/workqueue setup, frontend scan/attachment logic, and backend decompression/completion. The `mode` state (`INFLIGHT`, `FOLLOWED`, `FOLLOWED_NOINPLACE`) is key to understanding when in-place I/O is safe.
