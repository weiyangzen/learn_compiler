# Research: sources/bpf-next/arch/x86/include/asm/kvm-x86-pmu-ops.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/kvm-x86-pmu-ops.h`
Companion macro manifest for KVM x86 PMU backend operations. Its integration role is the same static-call generation pattern as the main KVM ops list, but focused on PMU emulation and mediated PMU flow; the main study point is which callbacks are optional (`deliver_pmi`, `cleanup`, `reset`) versus required.
