# Research: sources/bpf-next/arch/x86/include/asm/kprobes.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/kprobes.h`
Defines x86 kprobes architecture support types, optprobe template symbols, per-CPU control block, copied-instruction metadata, and key handlers. It integrates the instruction decoder, text patching, and trap handling; study boostable instruction handling and optimized-detour size limits, since those directly constrain probe safety.
