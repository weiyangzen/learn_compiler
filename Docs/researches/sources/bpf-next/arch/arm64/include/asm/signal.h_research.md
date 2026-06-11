# Research: sources/bpf-next/arch/arm64/include/asm/signal.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/signal.h`
Purpose: arm64-specific signal-address untagging rule. `arch_untagged_si_addr()` preserves the full tagged address for watchpoint `SIGTRAP/TRAP_BRKPT` but strips tags otherwise via `untagged_addr()`. Risk: this deliberately diverges by signal type for ABI compatibility.
