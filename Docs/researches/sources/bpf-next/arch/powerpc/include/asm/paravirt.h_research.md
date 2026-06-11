# Research: sources/bpf-next/arch/powerpc/include/asm/paravirt.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/paravirt.h`
- Purpose: paravirtualization helpers, mainly for PowerVM shared-processor behavior.
- Important symbols/config: `shared_processor` static key, steal-clock hook, yield/prod helpers issuing hypercalls, `yield_count_of`, idle/dispatched tests, and the higher-level `vcpu_is_preempted()` heuristic.
- Dependencies/integration: depends on paca/lppaca/hypervisor-call infrastructure, SPLPAR, KVM guest detection, and CPU-thread topology. It informs spinlock and scheduler heuristics.
- Risks/study notes: `vcpu_is_preempted()` is intentionally heuristic and speculative; comments explain why yield-count alone is insufficient and why sibling-thread/core checks are needed.
