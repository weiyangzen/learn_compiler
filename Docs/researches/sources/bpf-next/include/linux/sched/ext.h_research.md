# Research: sources/bpf-next/include/linux/sched/ext.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/ext.h`
Purpose: public/extensible scheduler-class header for `CONFIG_SCHED_CLASS_EXT`, enabling BPF-defined scheduling policies. It defines dispatch-queue IDs, queue structures, task extension state, and external diagnostics hooks.
Key symbols: public constants like `SCX_SLICE_*`, DSQ ID encoding flags, `struct scx_dispatch_q`, task/entity flags (`SCX_TASK_*`), `struct sched_ext_entity` embedded in `task_struct`, and diagnostic hooks (`sched_ext_dead()`, `print_scx_info()`).
Integration / risks / study notes: this is a major integration surface between scheduler core and BPF; field semantics around `ops_state`, `slice`, `dsq_vtime`, and reenqueue reasons are state-machine heavy. Many invariants are only documented in comments, so study queue ownership, locking domains, and config-gated cgroup interactions before changing consumers.
