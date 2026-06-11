# Research: sources/bpf-next/tools/sched_ext/include/scx/compat.bpf.h

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/include/scx/compat.bpf.h`
BPF-side kernel-version compatibility layer for evolving sched_ext kfuncs, enums, and semantics. It wraps renamed or signature-changed helpers such as DSQ move/dispatch APIs, `scx_bpf_select_cpu_and`, `scx_bpf_dsq_insert[_vtime]`, task slice/vtime setters, reenqueue APIs, NUMA idle-cpumask helpers, `scx_bpf_task_cgroup`, and feature tests like `__COMPAT_is_enq_cpu_selected()`. Integration role is source stability across multiple kernel releases using `__weak` ksym probes plus CO-RE type/enum existence checks. Main risk is semantic skew: wrappers often preserve API shape but not necessarily exact old/new behavior, so scheduler code may still need to understand the fallback path.
