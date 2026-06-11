# Research: sources/bpf-next/fs/bpf_fs_kfuncs.c

Source group: `group-003528-9e763b4e4419`
Grouped report: `Docs/researches/groups/group-003528-9e763b4e4419_research.md`

## `sources/bpf-next/fs/bpf_fs_kfuncs.c`
- Purpose: exports filesystem-related BPF kfuncs, primarily for BPF LSM programs, covering task exe-file access, path resolution, and restricted xattr read/write helpers.
- Key flow: `__bpf_kfunc_start_defs()` groups verifier-visible functions such as `bpf_get_task_exe_file`, `bpf_put_file`, `bpf_path_d_path`, `bpf_get_*_xattr`, `bpf_set/remove_dentry_xattr`; xattr helpers route through shared permission checks and `__vfs_*xattr` helpers, with locked and unlocked variants for hooks that do or do not already hold `inode_lock()`.
- Integration/risk notes: verifier metadata is critical here: `BTF_ID_FLAGS` marks acquire/release/sleepable semantics, `bpf_fs_kfuncs_filter()` rejects non-LSM callers, and `d_inode_locked_hooks` selects hooks that must use the locked variants. Security policy is intentionally narrow (`user.*` reads, `security.bpf.*` writes), and post-xattr LSM callbacks are skipped to avoid deadlock recursion.
