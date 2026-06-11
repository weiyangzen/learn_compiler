# Research: sources/bpf-next/include/linux/rseq.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rseq.h`
Purpose: high-level kernel-side restartable sequences control for registration state, slowpath handling, signal delivery, scheduler events, fork/exec reset, and optional slice extension hooks. Important symbols: `rseq_v2()`, `rseq_handle_slowpath()`, `rseq_signal_deliver()`, `rseq_sched_switch_event()`, `rseq_force_update()`, `rseq_alloc_align()`, plus debug/slice-extension entry points.
Dependencies/integration: depends on task-local `current->rseq`, scheduler context switches, generic entry/TIF behavior, signals, KVM guest transitions, and UAPI `struct rseq`. Risks/study notes: semantics change materially between ABI v1/v2 and across configs (`CONFIG_GENERIC_ENTRY`, `CONFIG_RSEQ_SLICE_EXTENSION`); many helpers assume exact call sites in scheduler/exit-to-user code.
