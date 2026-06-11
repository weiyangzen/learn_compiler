# Research: sources/binutils-gdb/gdb/obsd-nat.c

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/obsd-nat.c`
Purpose: native OpenBSD `ptrace` target support, especially thread enumeration and fork-event handling on the 1:1 rthreads model. Important symbols: `obsd_nat_target::pid_to_str`, `update_thread_list`, `wait`, `obsd_enable_proc_events`, `follow_fork`, and the no-op fork catchpoint insert/remove overrides. Dependencies/integration: extends `inf_ptrace_target`, uses `PT_GET_THREAD_*`, `PT_GET_PROCESS_STATE`, `PT_SET_EVENT_MASK`, thread-list helpers, and GDB inferior bookkeeping. Risks/study notes: behavior depends on OpenBSD `ptrace` event semantics; fork handling waits for the sibling process and conditionally retargets the stop to an existing inferior, so cross-inferior consistency matters.
