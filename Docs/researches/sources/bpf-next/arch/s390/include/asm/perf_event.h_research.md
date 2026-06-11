# Research: sources/bpf-next/arch/s390/include/asm/perf_event.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/perf_event.h`
s390 perf arch definitions: PMU state flags, sysfs event-attribute helper macros, perf callback declarations, `perf_arch_bpf_user_pt_regs`, and `perf_arch_fetch_caller_regs()` which synthesizes caller regs from the current frame. Dependencies include `struct stack_frame` for stack-pointer derivation and generic perf/event sysfs. Risk/study note: sampled register snapshots are intentionally partial/minimal, so consumers must not assume a fully populated register set.
