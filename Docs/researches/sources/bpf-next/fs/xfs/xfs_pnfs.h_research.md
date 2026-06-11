# Research: sources/bpf-next/fs/xfs/xfs_pnfs.h

Source group: `group-003705-b242d62215aa`
Grouped report: `Docs/researches/groups/group-003705-b242d62215aa_research.md`

## `sources/bpf-next/fs/xfs/xfs_pnfs.h`
Purpose: conditional pNFS block-layout API declarations.

Important symbols/configuration:
- Declares `xfs_fs_get_uuid`, `xfs_fs_map_blocks`, `xfs_fs_commit_blocks`, `xfs_break_leased_layouts` under `CONFIG_EXPORTFS_BLOCK_OPS`.
- Provides a no-op inline fallback for `xfs_break_leased_layouts` otherwise.

Dependencies/integration:
- Consumers can call layout-break logic unconditionally and rely on config-time stubbing.

Risks:
- Only `xfs_break_leased_layouts` is stubbed here; other pNFS entrypoints simply vanish when config is off.

Study notes:
- This header is a compile-time feature gate, not a runtime dispatch layer.
