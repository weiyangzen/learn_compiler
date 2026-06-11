# Research: sources/bpf-next/security/inode.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/inode.c`
Purpose: implements `securityfs`, the pseudo-filesystem exposing security/LSM control and status files.

Important symbols/configuration:
- Filesystem plumbing: `securityfs_fill_super`, `securityfs_get_tree`, `securityfs_init_fs_context`, `fs_type`.
- Creation/removal APIs: `securityfs_create_file`, `securityfs_create_dir`, `securityfs_create_symlink`, `securityfs_remove`.
- Inode cleanup: `securityfs_free_inode`.
- Under `CONFIG_SECURITY`, creates `/sys/kernel/security/lsm` via `lsm_read()`.

Dependencies:
- Uses VFS helpers like `simple_fill_super`, `simple_pin_fs`, `simple_start_creating`, `simple_recursive_removal`, and the global LSM id list from `lsm.h`.

Integration role:
- Shared infrastructure used by integrity/EVM and other security subsystems to publish runtime knobs and status.

Risks:
- Mount pinning/release must remain balanced, especially for root-level entries.
- `lsm_read()` lazily builds a static comma-separated list once; visible code assumes active LSM names never need regeneration.

Study notes:
- `securityfs_create_dentry()` is the core primitive; the exported helpers are thin wrappers.
- Root-level entries pin the filesystem mount automatically.
