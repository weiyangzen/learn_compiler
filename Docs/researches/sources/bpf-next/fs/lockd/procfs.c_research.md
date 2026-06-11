# Research: sources/bpf-next/fs/lockd/procfs.c

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/procfs.c`
- Purpose: procfs control surface for ending the lockd grace period.
- Important symbols: `nlm_end_grace_write()` accepts only inputs starting with `Y`, `y`, or `1` and calls `locks_end_grace(&ln->lockd_manager)`; `nlm_end_grace_read()` reports whether grace is over; `lockd_end_grace_proc_ops`; `lockd_create_procfs()` and `lockd_remove_procfs()`.
- Dependencies/configuration: built when `CONFIG_PROC_FS` is enabled; uses `simple_transaction_get()`, `simple_read_from_buffer()`, current task netns, and `struct lockd_net`.
- Integration role: lightweight administrative compatibility interface for querying and forcing grace-period completion from userspace.
- Risks: write parser is intentionally tiny; proc entries are global names but behavior is per-current-netns due to `current->nsproxy->net_ns`.
- Study notes: pair with `procfs.h`; this is a simple example of lockd using libfs helper APIs.
