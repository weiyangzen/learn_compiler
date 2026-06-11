# Research: sources/bpf-next/arch/s390/hypfs/inode.c

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/hypfs/inode.c`
Purpose/role: implements the s390 hypervisor pseudo-filesystem mount, inode lifecycle, file I/O, and dynamic tree rebuild via an `update` control file. Key items are `struct hypfs_sb_info`, `hypfs_fill_super()`, `hypfs_write_iter()`, and the helper creators `hypfs_mkdir()`, `hypfs_create_u64()`, `hypfs_create_str()`.

Dependencies/integration: uses VFS helpers (`get_tree_single`, `simple_dir_operations`, `simple_recursive_removal`), s390 environment checks (`machine_is_vm()`), and external tree builders (`hypfs_vm_create_files`, `hypfs_diag_create_files`). Risks/study notes: tree update state is tracked through global `hypfs_last_dentry` rather than per-superblock state, update writes are rate-limited to one per second, and file contents are duplicated on open under `sb_info->lock` to avoid readers racing the mutable backing strings.
