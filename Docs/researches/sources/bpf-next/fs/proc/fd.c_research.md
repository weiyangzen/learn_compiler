# Research: sources/bpf-next/fs/proc/fd.c

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/proc/fd.c`
- Purpose: implementation of `/proc/<pid>/fd` and `/proc/<pid>/fdinfo`, including symlink targets, per-fd metadata, lookup/readdir, and permission checks.
- Important symbols: `proc_fd_link()`, `proc_fd_instantiate()`, `proc_fdinfo_instantiate()`, `proc_lookupfd_common()`, `proc_readfd_common()`, `proc_fd_permission()`, `proc_fdinfo_permission()`, `seq_show()` for fdinfo payload.
- Dependencies: per-task file tables, ptrace access checks, file reference helpers (`fget_task`, `fget_task_next`), proc inode helpers (`proc_fd(inode)`), and fd lock reporting via `show_fd_locks()`.
- Integration role: this file provides the dynamic per-fd subtree referenced from `base.c` entry tables; it is one of the most frequently used proc per-task interfaces.
- Risks: lifetime and permission edges are important. Revalidation must cope with closed/reused fds, and fd symlinks are sensitive because they expose real paths. `proc_fd_permission()` intentionally relaxes access for same-thread-group `/proc/self/fd` use after setuid transitions.
- Study notes: compare `/fd` vs `/fdinfo`: same directory scan machinery, different inode instantiation and permission model. `tid_fd_update_inode()` dynamically derives symlink mode bits from the underlying file mode.
