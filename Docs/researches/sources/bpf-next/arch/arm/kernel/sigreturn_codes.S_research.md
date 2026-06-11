# Research: sources/bpf-next/arch/arm/kernel/sigreturn_codes.S

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/sigreturn_codes.S`
- Purpose: read-only table of ARM/Thumb/FDPIC sigreturn trampoline instruction snippets copied into user-visible memory.
- Important symbols/config: `sigreturn_codes`, slot macros `arm_slot`, `thumb_slot`, `arm_fdpic_slot`, `thumb_fdpic_slot`; uses `__NR_sigreturn`/`__NR_rt_sigreturn`; `CONFIG_CPU_THUMBONLY`.
- Dependencies: offsets for retcode words from `asm-offsets.h`, syscall numbering, assembler mode switching.
- Integration role: `signal.c` copies fixed words from this table into either the sigpage or user stack and computes entry offsets from its exact layout.
- Risks: layout is extremely fragile; comments note `signal.c` assumes exact word positions and even requires padding after the last entry.
- Study notes: ARM and Thumb snippets are stored as data, not executed in place from this section.
