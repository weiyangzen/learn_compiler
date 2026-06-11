# Research: sources/bpf-next/kernel/power/process.c

Source group: `group-003924-ccb306337d43`
Grouped report: `Docs/researches/groups/group-003924-ccb306337d43_research.md`

## `sources/bpf-next/kernel/power/process.c`
- Purpose: freezer implementation for PM transitions. It freezes/thaws userspace, kernel threads, and freezable workqueues around suspend/hibernate.
- Important symbols: `freeze_timeout_msecs`, `try_to_freeze_tasks()`, `freeze_processes()`, `freeze_kernel_threads()`, `thaw_processes()`, `thaw_kernel_threads()`.
- Dependencies: freezer core, OOM killer control, workqueue freezer hooks, task iteration via `for_each_process_thread`, wakeup-event checks, and suspend tracepoints.
- Integration role: shared prerequisite layer for both suspend and hibernate paths. `freeze_processes()` also disables usermode helpers and OOM killer interactions to stabilize system state before device freeze.
- Risks and study notes: failure paths are asymmetric by design: kernel-thread freeze failure thaws only kernel threads, leaving caller responsible for userspace thaw; abort-on-wakeup is built into the retry loop; diagnostics dump still-freezing tasks and workqueues, which is crucial when freeze hangs.
