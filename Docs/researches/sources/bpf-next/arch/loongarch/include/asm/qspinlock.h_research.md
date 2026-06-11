# Research: sources/bpf-next/arch/loongarch/include/asm/qspinlock.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/qspinlock.h`
- Purpose/keys: paravirt qspinlock extensions using static keys, per-CPU steal-time data, unfair TAS fallback in `virt_spin_lock()`, and `vcpu_is_preempted(cpu)` macro.
- Deps/role: layers KVM-aware heuristics onto generic qspinlock.
- Risks/notes: fallback intentionally sacrifices fairness to avoid preempted-holder pathologies; macro form avoids unintended NUMA cacheline traffic.
