# Research: sources/bpf-next/fs/open.c

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/open.c`
- Purpose: core VFS/open-path syscall implementation for truncate, fallocate, access/chdir/chroot, chmod/chown, file open/close, and helpers that bridge syscall argument parsing to filesystem `inode_operations`/`file_operations`.
- Important symbols: `do_truncate()`, `vfs_truncate()`, `do_ftruncate()`, `vfs_fallocate()`, `do_faccessat()`, `chmod_common()`, `chown_common()`, `do_dentry_open()`, `vfs_open()`, `build_open_how()`, `build_open_flags()`, `do_sys_openat2()`, `filp_close()`, `generic_file_open()`, `nonseekable_open()`, `stream_open()`.
- Dependencies: heavily tied to VFS/LSM/path lookup machinery such as `filename_lookup()`, `notify_change()`, `inode_permission()`, `security_*` hooks, `fsnotify_*`, mount write accounting, leases/delegations, and file descriptor helper macros (`CLASS`, `FD_ADD`).
- Integration role: normalizes open/truncate semantics before filesystem-specific callbacks run; this is the common enforcement point for flag validation, credential override for `access(2)`, fsnotify symmetry, write-access accounting, and compat syscall entrypoints.
- Risks: subtle correctness depends on lock/write-ordering and flag canonicalization; examples include `O_PATH` special handling, `RESOLVE_*` constraints in `openat2`, append/immutable/swapfile restrictions, retry-on-ESTALE loops, and correct symmetry between `fsnotify_open()` and later close paths.
- Study notes: `do_dentry_open()` is the main open lifecycle hub; `build_open_flags()` is the central parser for `open_how`; truncate/chmod/chown helpers show the standard Linux pattern of `mnt_want_write` + inode locking + LSM + `notify_change`.
