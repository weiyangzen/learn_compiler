# Research: sources/bpf-next/arch/x86/include/asm/intel_pt.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/intel_pt.h`
Defines Intel Processor Trace capability indices and the small public interface used by perf/PMU code to validate PT features or identify PT events. It is mostly a config-gated facade; the main study point is the stable capability enum mapping.
