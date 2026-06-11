# Research: sources/bpf-next/mm/shmem.c

Source group: `group-004016-c6160793c0a7`
Grouped report: `Docs/researches/groups/group-004016-c6160793c0a7_research.md`

## `sources/bpf-next/mm/shmem.c`
- Purpose: main tmpfs/shmem implementation, covering inode/superblock lifecycle, page-cache and swap interaction, file/VMA operations, mount parsing, xattrs/ACLs/quota hooks, hugepage policy, and the minimal `!CONFIG_SHMEM` fallback.
- Important symbols: `struct shmem_falloc`, `struct shmem_options`, `shmem_inode_acct_blocks()/shmem_recalc_inode()`, `shmem_add_to_page_cache()/shmem_delete_from_page_cache()`, `shmem_swapin_folio()`, `shmem_get_folio_gfp()`, `shmem_writeout()`, `shmem_undo_range()`, `shmem_setattr()`, `shmem_fill_super()`, `shmem_parse_one()`, `shmem_init()`.
- Configuration surface: heavily split by `CONFIG_SHMEM`, `CONFIG_TMPFS`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_TMPFS_QUOTA`, `CONFIG_TMPFS_XATTR`, `CONFIG_UNICODE`, `CONFIG_NUMA`, and `CONFIG_USERFAULTFD`. Boot/sysfs knobs include `transparent_hugepage_shmem=`, `transparent_hugepage_tmpfs=`, `thp_shmem=`, and `/sys/.../shmem_enabled`.
- Dependencies and integration: ties VFS (`super_operations`, inode/file ops), MM/xarray/folios, swap layer, memcg accounting, NUMA mempolicy, quota, LSM xattr setup, userfaultfd, and THP policy together. Exports shared helpers such as `shmem_get_folio()`, `shmem_writeout()`, `shmem_file_setup*()`, `shmem_zero_setup*()`, and `shmem_read_folio_gfp()`.
- Risks: this file is concurrency-heavy and stateful. Correctness depends on lock ordering across `i_rwsem`, `inode->i_lock`, xarray locks, RCU lookups, and swapcache/pagecache transitions. Accounting is intentionally incremental and easy to regress, especially around truncation, swapin/writeout fallback, fallocate rollback, and large-folio splitting.
- Study notes: the main execution paths are `shmem_fault() -> shmem_get_folio_gfp()`, `shmem_writeout()`, `shmem_swapin_folio()`, and `shmem_fallocate()/shmem_undo_range()`. For mount behavior, read `shmem_fs_parameters`, `shmem_parse_one()`, `shmem_reconfigure()`, and `shmem_fill_super()` together.
