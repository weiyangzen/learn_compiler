# Research: sources/bpf-next/include/uapi/linux/kernel-page-flags.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/kernel-page-flags.h`
Purpose: stable page-flag bit positions exported to userspace, e.g. via pagemap/kpageflags tools. Important symbols: `KPF_*` indexes from `LOCKED` through `PGTABLE`. Dependencies/integration: pure constant header, consumed by memory-inspection tools that decode bitsets returned from kernel interfaces. Risks/study notes: values are stable ABI bits, not necessarily a full mirror of internal page flags; comments note unused/reserved evolution.
