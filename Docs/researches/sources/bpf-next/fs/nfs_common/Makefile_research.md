# Research: sources/bpf-next/fs/nfs_common/Makefile

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs_common/Makefile`
- Purpose: Kbuild manifest for NFS code shared by client and server.
- Important symbols/configuration: Builds `nfs_acl.o` when `CONFIG_NFS_ACL_SUPPORT`, `nfs_localio.o` from `nfslocalio.o localio_trace.o` when `CONFIG_NFS_COMMON_LOCALIO_SUPPORT`, `grace.o` with `CONFIG_GRACE_PERIOD`, `nfs_ssc.o` with `CONFIG_NFS_V4_2_SSC_HELPER`, and `common.o` with `CONFIG_NFS_COMMON`. `CFLAGS_localio_trace.o += -I$(src)` supports local trace header inclusion.
- Dependencies/integration: This is the configuration join point between NFS client/server common libraries and Kconfig selections in client/server trees.
- Risks/study notes: The split between `CONFIG_NFS_COMMON_LOCALIO_SUPPORT` here and `CONFIG_NFS_LOCALIO` in server/client code is worth tracking when studying which LOCALIO pieces are always available versus endpoint-specific.
