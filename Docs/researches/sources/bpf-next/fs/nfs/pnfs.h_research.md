# Research: sources/bpf-next/fs/nfs/pnfs.h

Source group: `group-003615-57455bf23ef0`
Grouped report: `Docs/researches/groups/group-003615-57455bf23ef0_research.md`

## `sources/bpf-next/fs/nfs/pnfs.h`
- Purpose: public internal header for the NFS pNFS client subsystem. It defines flags, core structs, layout-driver ops, deviceid abstractions, inline helpers, and exported function prototypes, with `CONFIG_NFS_V4` and `CONFIG_NFS_V4_2` feature gating.
- Important symbols/configuration: lseg flags `NFS_LSEG_*`; layout-header flags `NFS_LAYOUT_*`; policy flags `PNFS_LAYOUTRET_ON_SETATTR`, `PNFS_LAYOUTRET_ON_ERROR`, `PNFS_READ_WHOLE_PAGE`, `PNFS_LAYOUTGET_ON_OPEN`; core structs `pnfs_layout_segment`, `pnfs_layout_hdr`, `pnfs_layoutdriver_type`, `nfs4_deviceid_node`, `pnfs_commit_ops`; many inline helpers like `pnfs_enabled_sb`, `pnfs_layout_is_valid`, `pnfs_get_lseg`, `pnfs_commit_list`, `pnfs_layoutcommit_outstanding`, `pnfs_return_layout`, range helpers `pnfs_end_offset`/`pnfs_lseg_range_intersecting`.
- Dependencies: NFS page and server types from `<linux/nfs_fs.h>` and `<linux/nfs_page.h>`; workqueue/refcount infrastructure; function contracts for `pnfs.c`, `pnfs_dev.c`, `pnfs_nfs.c`, and NFSv4 proc code.
- Integration role: this is the contract surface between generic NFS code and layout drivers. Layout drivers must implement `pnfs_layoutdriver_type`; the rest of NFS includes this header to decide whether pNFS is active and to call into layout/device/commit helpers. The `#else` stubs provide no-op behavior when NFSv4/pNFS is disabled.
- Risks: this header defines many ABI-like internal interfaces across multiple compilation units; flag semantics must stay synchronized with implementations. The fallback stub section can hide missing functionality at build time, so callers must rely on feature tests like `pnfs_enabled_sb`.
- Study notes: use this file as the map before reading `pnfs.c`. The inline helpers explain expected object ownership and fast-path behavior more clearly than some call sites.
