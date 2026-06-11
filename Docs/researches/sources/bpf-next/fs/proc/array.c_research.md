# Research: sources/bpf-next/fs/proc/array.c

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/proc/array.c`
- Purpose: seqfile renderers for many `/proc/<pid>` text views, especially `status`, `stat`, `statm`, signal/capability rendering, and optional `children`.
- Important symbols: `proc_task_name()`, `proc_pid_status()`, `do_task_stat()`, `proc_tid_stat()`, `proc_tgid_stat()`, `proc_pid_statm()`, `render_sigset_t()`, `task_sig()`, `task_cap()`, `task_seccomp()`.
- Configuration: conditional output for `CONFIG_PID_NS`, `CONFIG_SECCOMP`, `CONFIG_SECCOMP_FILTER`, `CONFIG_TRANSPARENT_HUGEPAGE`, and optional `CONFIG_PROC_CHILDREN`.
- Dependencies: reads task credentials, signals, cpumasks, seccomp state, mm stats, namespace-relative pids, scheduler counters, and architecture hooks like `arch_prctl_spec_ctrl_get()` and `arch_proc_pid_thread_features()`.
- Integration role: backs the human-readable process inspection files declared in `base.c`; many proc entries are thin wrappers around these formatters.
- Risks: proc ABI stability matters here because userspace parsers depend on field order and formatting, especially `/proc/<pid>/stat`. Access is intentionally racy in places; exposing stable enough snapshots without heavy locking is the design tradeoff.
- Study notes: `/proc/<pid>/stat` formatting in `do_task_stat()` is dense and ABI-sensitive; treat it as append-only/ordering-sensitive output logic. `proc_pid_status()` is easier to read and shows how namespace/idmap rendering works.
