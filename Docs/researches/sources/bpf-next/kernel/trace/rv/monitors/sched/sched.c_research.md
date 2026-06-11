# Research: sources/bpf-next/kernel/trace/rv/monitors/sched/sched.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sched/sched.c`
Purpose/integration: registers `rv_sched` as the container for scheduler-related monitors such as `nrp`, `sco`, `scpd`, `snep`, `snroc`, `sssw`, and `sts`.  
Symbols/config/deps: `rv_sched` has descriptive metadata but null control callbacks.  
Risks/study notes: container enable/disable behavior is provided externally by `rv.c` by walking child monitors.
