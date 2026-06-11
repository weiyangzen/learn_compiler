# Research: sources/bpf-next/arch/x86/purgatory/stack.S

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/purgatory/stack.S`
Defines a page-aligned data-section stack for the loaded kernel handoff. It is simple but ABI-relevant because purgatory cannot depend on the previous kernel’s stack memory surviving unchanged.
