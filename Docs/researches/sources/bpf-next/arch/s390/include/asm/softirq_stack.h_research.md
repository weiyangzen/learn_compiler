# Research: sources/bpf-next/arch/s390/include/asm/softirq_stack.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/softirq_stack.h`
Minimal CONFIG-gated helper to run `__do_softirq` on the per-CPU async stack using `call_on_stack()`. It depends on `asm/lowcore.h` and `asm/stacktrace.h`; the study point is that stack-switch mechanics are shared with the generic stacktrace helper macros.
