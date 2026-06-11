# Research: sources/bpf-next/fs/proc/generic.c

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/proc/generic.c`
- Purpose: generic procfs tree management for non-task proc entries: `proc_dir_entry` allocation, registration/removal, name translation, lookup/readdir, seq/single wrappers, and inode metadata handling.
- Important symbols: `proc_register()`, `__proc_create()`, `proc_create_data()`, `proc_create_seq_private()`, `proc_create_single_data()`, `proc_lookup_de()`, `proc_readdir_de()`, `remove_proc_entry()`, `remove_proc_subtree()`, `proc_simple_write()`.
- Data structures: proc subdirectories are stored in an rbtree under `proc_subdir_lock`; dynamic inode numbers come from `proc_inum_ida` with a high range starting at `PROC_DYNAMIC_FIRST`.
- Dependencies: `struct proc_dir_entry`, proc root state from `internal.h`, VFS inode/dentry operations, seq_file wrappers, IDA allocator, and proc-specific rundown/refcount helpers like `pde_get/pde_put`.
- Integration role: this is the generic procfs infrastructure that modules and core kernel code use to create/remove `/proc` entries; the simpler proc files in this subset all sit on top of it.
- Risks: registration/removal races are central. The code tracks in-use state and avoids negative dentries for proc lookups; bad lifetime handling here would corrupt the proc namespace or leak entries. Removal of “permanent” entries is explicitly warned against.
- Study notes: start with `proc_register()` and `__proc_create()` to understand object lifetime, then read `proc_lookup_de()` / `proc_readdir_de()` to see how the in-memory proc tree maps to dentries/inodes.
