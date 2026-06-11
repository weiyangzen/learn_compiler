# Research: sources/bpf-next/fs/xfs/xfs_ioctl.c

Source group: `group-003703-0f127b3b86a1`
Grouped report: `Docs/researches/groups/group-003703-0f127b3b86a1_research.md`

## `sources/bpf-next/fs/xfs/xfs_ioctl.c`
- Purpose: main XFS ioctl implementation and dispatcher for filesystem geometry, bulk inode enumeration, file attributes, mapping queries, growfs, health/scrub, handle-based operations, and maintenance controls.
- Important symbols: `xfs_ioc_fsbulkstat`, `xfs_ioc_bulkstat`, and `xfs_ioc_inumbers` front bulk inode APIs; `xfs_bulk_ireq_setup/teardown` validate v5 bulk requests; `xfs_fileattr_get` and `xfs_fileattr_set` implement xflags/project/extsize/cowextsize changes; `xfs_file_ioctl` dispatches commands.
- Integration/dependencies: ties VFS ioctl entrypoints to bulkstat/inumbers walkers, scrub/health modules, fsmap, exchange-range, DAX/xflag state, quota, reserve-block accounting, label/superblock update logic, and realtime/zoned geometry helpers.
- Risks: this file is ABI-heavy and usercopy-heavy; many paths are privilege-gated and must distinguish shutdown/read-only/write-allowed states correctly. Attribute-setting mixes quota allocation, DAX cache invalidation preparation, and transactional inode updates. Bulk iteration semantics depend on precise `lastino` cursor handling.
- Study notes: there are two bulkstat generations here. The older `xfs_fsop_bulkreq` API uses legacy `xfs_bstat`/`xfs_inogrp` formatters, while the v5 API uses `struct xfs_bulk_ireq` plus flags like `XFS_BULK_IREQ_NREXT64` and `XFS_BULK_IREQ_METADIR`.
