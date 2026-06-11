# Research: sources/bpf-next/arch/x86/include/asm/suspend_64.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/suspend_64.h`
- Defines 64-bit `saved_context`, including full `pt_regs`, segment selectors, FS/GS bases, control regs, MSRs, descriptors, and EFER.
- Integration is ACPI wakeup and hibernation restore. Risks: packed layout is explicitly constrained to avoid unaligned members; comments say assembly and `cpu.c` save/restore code must be checked if it changes.
