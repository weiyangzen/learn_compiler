# Research: sources/bpf-next/fs/proc/inode.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/inode.c`
- Purpose: core procfs inode and regular-file plumbing. It allocates/frees `struct proc_inode`, defines `proc_sops`, maps `proc_dir_entry` metadata into VFS inodes via `proc_get_inode()`, and wraps `proc_ops` callbacks for read/write/ioctl/mmap/open/release.
- Important symbols/config: `proc_alloc_inode()`, `proc_free_inode()`, `proc_evict_inode()`, `proc_invalidate_siblings_dcache()`, `use_pde()/unuse_pde()`, `proc_entry_rundown()`, `proc_reg_open()/proc_reg_release()`, and the `proc_reg_*` / `proc_iter_*` `file_operations` tables. `CONFIG_COMPAT` selects compat ioctl tables.
- Dependencies/integration: depends on `internal.h` types (`proc_inode`, `proc_dir_entry`, `pde_opener`) plus pid/sysctl eviction hooks from other procfs code. `proc_get_inode()` is the bridge from procfs metadata to VFS mode/iops/fops.
- Risks/study notes: lifetime handling is the hard part. Non-permanent PDEs use `in_use` refcounting plus opener tracking so module unload/remove can force `->release`. `proc_invalidate_siblings_dcache()` mixes RCU, superblock active refs, and alias invalidation; bugs here would be stale dentries or use-after-free.
