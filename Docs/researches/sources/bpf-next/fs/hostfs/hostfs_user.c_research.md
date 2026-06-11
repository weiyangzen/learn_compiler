# Research: sources/bpf-next/fs/hostfs/hostfs_user.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hostfs/hostfs_user.c`
- Purpose: host-side syscall/libc wrapper layer implementing the operations declared in `hostfs.h`.
- Important symbols: `statx_to_hostfs()`, `stat_file()`, simple wrappers for access/open/read/write/fsync, metadata mutation in `set_attr()`, path operations (`make_symlink`, `rename2_file`, etc.), and `do_statfs()`.
- Dependencies: host libc/syscalls (`statx`, `pread64`, `pwrite64`, `futimes`, `statfs64`, `syscall(SYS_renameat2, ...)`), plus `os_makedev()` from UML OS support.
- Integration role: converts host kernel/userspace metadata into the compact `hostfs_*` structs consumed by the kernel half, and returns Linux-style negative errno values.
- Risks/study notes: `set_attr()` explicitly does not handle ctime. `rename2_file()` only supports architectures with hardcoded syscall numbers if libc lacks `SYS_renameat2`; unsupported platforms degrade to `-EINVAL`. `access_file()` overwrites, not accumulates, `mode` for read then ORs write/exec, which is fine but worth noticing.
