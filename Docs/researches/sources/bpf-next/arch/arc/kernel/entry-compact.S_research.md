# Research: sources/bpf-next/arch/arc/kernel/entry-compact.S

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/entry-compact.S`
This is the ARCompact counterpart to the ARCv2 entry code, with a different vector layout and two-level interrupt model support. It implements level-1/level-2 IRQ entry, memory service, protection violation vs misalignment dispatch, and the ARCompact-specific return path that handles nested A1/A2 interrupt state and preemption-count adjustments. It includes shared syscall/exception logic from `entry.S`. Risks center on complex L1/L2 interrupt interactions and the need to preserve hardware context rules unique to ARC700-class cores.
