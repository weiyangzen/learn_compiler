# Research: sources/bpf-next/fs/dlm/main.c

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/main.c`
- Purpose: module entry/exit for the DLM subsystem.
- Important symbols: global workqueue `dlm_wq`; `init_dlm()` / `exit_dlm()`; exported symbols `dlm_new_lockspace`, `dlm_release_lockspace`, `dlm_lock`, `dlm_unlock`.
- Dependencies: initialization order spans `memory`, `midcomms`, `lockspace`, `config`, debugfs, userspace device support, and plock support.
- Integration role: bootstraps allocator caches before comms/lockspace logic, and tears them down in reverse order.
- Risks: failure unwinding is manual and order-sensitive; `dlm_wq` must exist for later deferred work elsewhere in the subsystem.
- Study notes: tracepoints are instantiated here via `CREATE_TRACE_POINTS`.
