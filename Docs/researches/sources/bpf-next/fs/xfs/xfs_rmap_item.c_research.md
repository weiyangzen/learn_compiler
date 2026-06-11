# Research: sources/bpf-next/fs/xfs/xfs_rmap_item.c

Source group: `group-003706-c38c2198f754`
Grouped report: `Docs/researches/groups/group-003706-c38c2198f754_research.md`

## `sources/bpf-next/fs/xfs/xfs_rmap_item.c`
- Purpose: deferred-log intent/done item implementation for reverse-mapping btree updates, mirroring the refcount intent model.
- Important symbols: `xfs_rui_init`, `xfs_rui_release`, `xfs_rmap_update_create_intent`, `xfs_rmap_update_create_done`, `xfs_rmap_defer_add`, `xfs_rmap_update_finish_item`, `xfs_rmap_recover_work`, defer-op descriptors `xfs_rmap_update_defer_type` / `xfs_rtrmap_update_defer_type`, and recovery ops `xlog_rui_item_ops`, `xlog_rud_item_ops`.
- Configuration/feature branches: separate RT item types (`XFS_LI_RUI_RT`, `XFS_LI_RUD_RT`) under `CONFIG_XFS_RT`; non-RT builds treat recovered RT items as corruption.
- Dependencies: transaction/log/AIL infrastructure, deferred-op framework, rmap executor (`xfs_rmap_finish_one`), rtgroup/AG grouping, and log recovery helpers.
- Integration role: crash-recoverable journaling layer for rmapbt updates, used by extent mapping/unmapping/conversion/free/alloc operations elsewhere in XFS.
- Risks: encoded `xfs_map_extent.me_flags` are dense and type-sensitive; recovery validates owner, file offset, physical extent, and flags before replay. Lifetime rules mirror CUI/CUD complexity.
- Study notes: compare directly with `xfs_refcount_item.c`; the structure is nearly parallel, but the encoded payload is richer because rmap tracks owner/fork/state/type.
