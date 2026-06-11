# Research: sources/bpf-next/fs/read_write.c

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/read_write.c`
- **Purpose:** Central VFS implementation for seek/read/write/readv/writev/pread/pwrite/sendfile/copy_file_range-related generic helpers and syscalls.
- **Important symbols/config:** Core helpers include `vfs_setpos`, `generic_file_llseek_size`, `generic_llseek_cookie`, `rw_verify_area`, `kernel_read`, `kernel_write`, `vfs_read`, `vfs_write`, `vfs_iter_read/write`, `vfs_copy_file_range`, `generic_write_check_limits`, `generic_write_checks`, and `generic_file_rw_checks`. Exports `generic_ro_fops`.
- **Dependencies:** Heavy use of file operation callbacks (`read_iter`, `write_iter`, `copy_file_range`, `remap_file_range`), security hooks, fsnotify, iov_iter import, splice, and compat syscall plumbing.
- **Integration role:** This is shared VFS infrastructure that most filesystems and kernel subsystems build on. `ramfs` uses several generic file helpers defined or referenced here.
- **Risks:** Many subtle ABI and locking behaviors live here: `SEEK_CUR` synchronization, signed vs unsigned offsets, partial-success semantics for copy operations, compat overflow behavior, and the rule that `->read_iter` and `->read` both being present is treated as unsupported for kernel IO wrappers.
- **Study notes:** Split into conceptual blocks: seek helpers, basic read/write paths, vectored IO, sendfile/copy_file_range, then write-limit enforcement. This file is a key VFS ABI reference.
