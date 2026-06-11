# Research: sources/bpf-next/include/linux/shmem_fs.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/shmem_fs.h`
- Purpose: internal tmpfs/shmem inode and superblock definitions plus cross-subsystem shmem APIs.
- Important symbols: flags `SHMEM_F_NORESERVE`, `SHMEM_F_LOCKED`, `SHMEM_F_MAPPING_FROZEN`; `struct shmem_inode_info`; `struct shmem_sb_info`; allocation/read helpers like `shmem_file_setup*()`, `shmem_get_folio()`, `shmem_read_folio_gfp()`, `shmem_truncate_range()`, `shmem_charge()`, and hugepage/quota helpers.
- Dependencies/configuration: heavily conditioned by `CONFIG_SHMEM`, `CONFIG_TRANSPARENT_HUGEPAGE`, and `CONFIG_TMPFS_QUOTA`; depends on VFS, swap, NUMA policy, xattrs, userfaultfd, and quota infrastructure.
- Integration role: exposes tmpfs internals to mm/VFS/users such as anonymous shared mappings, tmpfs files, swap accounting, hugepage policy, and quota management.
- Risks: many helpers are config stubs, and state fields like `fallocend`, `flags`, shrink/swap lists, and quota pointers are tightly coupled to mm/shmem.c invariants; `shmem_freeze()` requires exclusive inode lock.
- Study notes: `SHMEM_I()` and `shmem_file()` are key type/feature checks; `SHMEM_F_MAPPING_FROZEN` is notable because it is kernel-internal and distinct from user-visible file seals.
