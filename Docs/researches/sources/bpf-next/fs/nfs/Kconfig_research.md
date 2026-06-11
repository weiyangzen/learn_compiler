# Research: sources/bpf-next/fs/nfs/Kconfig

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/nfs/Kconfig`
Purpose: build-time configuration for the NFS client, protocol versions, pNFS layouts, FS-Cache support, DNS mode, debug flags, and selected protocol features. Important symbols/configuration: `CONFIG_NFS_FS`, `CONFIG_NFS_V{2,3,4}`, `CONFIG_NFS_FSCACHE` selecting `NETFS_SUPPORT` and `FSCACHE`, pNFS layout configs (`PNFS_FILE_LAYOUT`, `PNFS_BLOCK`, `PNFS_FLEXFILE_LAYOUT`), and `NFS_DISABLE_UDP_SUPPORT`. Integration role: controls whether the netfs/fs-cache subset is even compiled into the NFS client and what layout drivers/modules are linked. Risk: these options define feature matrix and dependencies; `NFS_FSCACHE` is the key bridge from NFS into the netfs/fscache code above.
