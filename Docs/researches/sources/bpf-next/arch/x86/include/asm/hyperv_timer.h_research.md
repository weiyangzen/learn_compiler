# Research: sources/bpf-next/arch/x86/include/asm/hyperv_timer.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/hyperv_timer.h`
Defines `hv_get_raw_timer()` as `rdtsc_ordered()`. It is a trivial Hyper-V-facing timer abstraction with no independent policy.
