# Research: sources/bpf-next/fs/xfs/libxfs/xfs_rtgroup.h

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_rtgroup.h`
Purpose: declares the in-core `xfs_rtgroup` structure, RT-group reference helpers, address/geometry conversions, lock flags, and RT-group public APIs.

Important symbols/configuration:
- `enum xfs_rtg_inodes` defines per-group metadata inode slots: bitmap, summary, rmap, refcount.
- `struct xfs_rtgroup` embeds generic `struct xfs_group`, inode pointers, extent count, and either summary-cache or zoned open-zone state.
- Inline accessors (`rtg_mount`, `rtg_rgno`, `rtg_bitmap`, `rtg_rmap`, etc.) hide layout details.
- Conversion helpers (`xfs_rtb_to_rgno`, `xfs_rtb_to_rgbno`, `xfs_rtx_to_rgbno`, `xfs_rtb_to_daddr`, `xfs_daddr_to_rtb`) are core ABI-like geometry utilities.
- Under `CONFIG_XFS_RT`, this header exposes allocation/init/locking/metadata inode and RTSB APIs; otherwise many operations compile to stubs.

Dependencies/integration:
- Built on generic group infrastructure (`xfs_group_get/grab/hold/next_range`) from `xfs_group.h`.
- Conversion helpers depend on cached mount geometry in `mp->m_groups[XG_TYPE_RTG]`, which is populated from superblock state.
- `xfs_rtginode_path` names metadata files as `"rgno.shortname"` and is used by metadir operations.

Risks:
- Several helpers assert `xfs_has_rtgroups`; callers must not use RTG-only conversions on legacy realtime layouts.
- `xfs_rtb_to_daddr` / `xfs_daddr_to_rtb` have special behavior when `has_daddr_gaps` is false; incorrect group geometry setup would break on-disk addressing.
- Header contains a duplicate declaration of `xfs_rtginode_irele`, harmless but notable.

Study notes:
- This header is the main map for how RT-group logical numbers, per-group block numbers, and device addresses relate.
- Zoned RT devices reuse the same structure but reinterpret the union field and free-space semantics.
