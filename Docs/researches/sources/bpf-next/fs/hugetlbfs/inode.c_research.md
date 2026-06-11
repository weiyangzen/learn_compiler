# Research: sources/bpf-next/fs/hugetlbfs/inode.c

Source group: `group-003594-6e330562260b`
Grouped report: `Docs/researches/groups/group-003594-6e330562260b_research.md`

## `sources/bpf-next/fs/hugetlbfs/inode.c`
- Purpose: full hugetlbfs implementation: mount option parsing, inode/superblock setup, file operations, mmap preparation, read path, fallocate/punch-hole/truncate handling, writeback-facing inode teardown, and internal kernel hugetlbfs mounts.
- Important symbols: `struct hugetlbfs_fs_context` carries parsed mount state; `hugetlbfs_file_mmap_prepare` reserves huge pages and installs hugetlb VMA semantics; `hugetlbfs_read_iter` reads hugetlb folios directly from page cache with HWPOISON-aware truncation; `remove_inode_hugepages` / `hugetlb_unmap_file_folio` handle truncate and hole-punch races with mappings; `hugetlbfs_fallocate`, `hugetlbfs_punch_hole`, and `hugetlb_vmtruncate` are the main mutation paths; `hugetlbfs_get_inode` allocates reserve maps for regular files/symlinks.
- Configuration: mount parameters are `uid`, `gid`, `mode`, `nr_inodes`, `pagesize`, `size`, `min_size`; `hugetlbfs_validate` converts byte/percent sizes into hugepage counts. The filesystem type advertises `FS_ALLOW_IDMAP`.
- Dependencies: deep coupling to hugetlb internals (`hstate`, `hugetlb_reserve_pages`, `alloc_hugetlb_folio`, per-VMA hugetlb locks, subpools, reservation maps), page cache/folio APIs, simple VFS directory helpers, tracepoints, and migration support under `CONFIG_MIGRATION`.
- Integration role: provides both user-visible mounts (`hugetlbfs_fs_type`) and internal per-hstate kernmounts (`hugetlbfs_vfsmount[]`) used by `hugetlb_file_setup` for SHM and pseudo-files.
- Risks: concurrency is intricate around fault mutexes, `i_mmap` walkers, and VMA locks; reservation accounting must stay consistent across truncate, fallocate, and mmap; write support is intentionally atypical (`write_begin` returns `-EINVAL`, population mostly comes from faults/fallocate); internal mount creation is partially optional per hstate, so callers must handle `NULL` mounts.
- Study notes: read the file in three layers: mount/superblock setup, inode/file operations, then hugetlb-specific memory-accounting paths. `hugetlbfs_file_mmap_prepare`, `hugetlbfs_fallocate`, and `remove_inode_hugepages` are the highest-value functions for behavior.
