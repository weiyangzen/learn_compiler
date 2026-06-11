# Research: sources/bpf-next/fs/nfs/blocklayout/blocklayout.h

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/nfs/blocklayout/blocklayout.h`
Purpose: private definitions for the pNFS block layout driver. Important symbols/configuration: volume/device/map/extent/layout structs (`pnfs_block_volume`, `pnfs_block_dev`, `pnfs_block_extent`, `pnfs_block_layout`), constants limiting UUID/device counts, block-size helpers, and prototypes for `dev.c`, `extent_tree.c`, and `rpc_pipefs.c`. Dependencies/integration: extends generic pNFS/NFS types with block-layout-specific metadata, including extent-state bits and device mapping callbacks used by `blocklayout.c`. Study note: this header defines the driver’s effective in-memory ABI, especially extent/device modeling and the relationship between layout headers and red-black-tree extent storage.
