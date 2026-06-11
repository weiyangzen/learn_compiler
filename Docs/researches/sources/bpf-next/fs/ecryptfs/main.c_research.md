# Research: sources/bpf-next/fs/ecryptfs/main.c

Source group: `group-003562-6a4e9e358027`
Grouped report: `Docs/researches/groups/group-003562-6a4e9e358027_research.md`

## `sources/bpf-next/fs/ecryptfs/main.c`
- Purpose: module entry/exit, filesystem registration, mount option parsing/validation, superblock setup, sysfs exposure, lower-file reference management, and slab-cache initialization.
- Important symbols/configuration: module params `ecryptfs_verbosity`, `ecryptfs_message_buf_len`, `ecryptfs_message_wait_timeout`, `ecryptfs_number_of_users`; lower-file refcount API `ecryptfs_get_lower_file()` / `ecryptfs_put_lower_file()`; mount-option parser `ecryptfs_parse_param()` over `ecryptfs_fs_param_spec`; validation in `ecryptfs_validate_options()`; superblock creation in `ecryptfs_get_tree()`; caches described by `ecryptfs_cache_infos`; module init/exit in `ecryptfs_init()` / `ecryptfs_exit()`.
- Dependencies: fs_context API, VFS superblock helpers, sysfs, kernel module framework, lower-path lookup, crypto cache helpers, kthread/messaging/crypto init routines, and many structs/prototypes from `ecryptfs_kernel.h`.
- Integration role: this is the top-level orchestrator. It converts mount options into `mount_crypt_stat`, validates keys/ciphers, wires dentry/xattr/super ops, allocates slab caches, initializes subsystem helpers, and registers the `ecryptfs` filesystem type.
- Risks: mount-time behavior depends on many interrelated options (`sig`, cipher, xattr metadata, encrypted view, filename encryption); FIPS mode hard-disables the filesystem; recursion/idmapped mounts/casefolded lower dirs are rejected by code in this and related files; verbosity can log secrets.
- Study notes: `ecryptfs_get_tree()` enforces read-only mounts for encrypted-view mode and lower read-only mounts. The cache table is a useful index of all core private object types used across the subsystem.
