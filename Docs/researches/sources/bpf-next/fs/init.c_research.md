# Research: sources/bpf-next/fs/init.c

Source group: `group-003594-6e330562260b`
Grouped report: `Docs/researches/groups/group-003594-6e330562260b_research.md`

## `sources/bpf-next/fs/init.c`
- Purpose: early-init VFS helpers that mimic syscalls without userspace file descriptors or user pointers.
- Important symbols: `init_mount`, `init_umount`, `init_pivot_root`, `init_chdir`, `init_chroot`, `init_chown`, `init_chmod`, `init_stat`, `init_mkdir`, `init_dup`. These wrap `kern_path`, `path_mount`, `path_umount`, `path_pivot_root`, `chmod_common`, `chown_common`, and filename-based helpers.
- Dependencies: generic VFS path lookup and permission helpers, `internal.h` private entry points, LSM hook `security_path_chroot`, capability checks (`CAP_SYS_CHROOT`), and `CLASS(filename_kernel, ...)` RAII-style filename helpers.
- Integration role: used by early boot / init code that must manipulate mounts and filesystem state before normal userspace syscall context exists.
- Risks: these helpers bypass fd-based mediation and assume kernel callers provide valid kernel strings and sequencing; `init_dup` returns `0` after installing the fd rather than the fd number, which is notable if reading it with syscall expectations.
- Study notes: this file is mostly glue; the key value is seeing which internal VFS entry points exist for early boot.
