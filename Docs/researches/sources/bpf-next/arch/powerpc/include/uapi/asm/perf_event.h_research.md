# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/perf_event.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/perf_event.h`
Purpose: reserves bit 63 of `perf_event_attr.config` as the PPC EBB request flag. Dependencies/integration: consumed by perf userspace; risk/study note: small but ABI-defining.
