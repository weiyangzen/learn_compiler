# Research: sources/bpf-next/arch/x86/events/amd/core.c

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/events/amd/core.c`
- Purpose and key symbols: main AMD PMU implementation for architectural counters, cache-event tables, event constraints, IRQ/NMI handling, perfmon v2 global control, NB sharing, LBR/BRS integration, sysfs attributes, and KVM virtualization toggles.
- Dependencies, integration, risks, study notes: depends on generic x86 perf infrastructure, APIC/NMI/MSR helpers, optional LBR/BRS backends, and topology/NB sharing across CPUs; study the constraint machinery (`pair_constraint`, NB owners), perfmon-v2 split (`PerfCntrGlobal*` MSRs), and overflow-window logic, since most AMD-specific scheduling/PMI behavior is encoded here.
