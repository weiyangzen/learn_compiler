# Research: sources/bpf-next/arch/x86/include/asm/suspend_32.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/suspend_32.h`
- Defines 32-bit `saved_context` with control regs, MSRs, descriptor tables, task registers, and GS, plus restore code symbols.
- Integration is low-level suspend/hibernate state save/restore. Risks: packed layout and comment-driven assumptions about which segment registers are already in `pt_regs`.
