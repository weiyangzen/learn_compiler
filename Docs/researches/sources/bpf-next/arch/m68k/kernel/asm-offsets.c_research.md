# Research: sources/bpf-next/arch/m68k/kernel/asm-offsets.c

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/kernel/asm-offsets.c`
Purpose: generate assembly-visible structure offsets/constants. Key symbols: `DEFINE()` entries for `task_struct`, `thread_struct`, `thread_info`, `pt_regs`, signals, bootinfo, Amiga custom/CIA state, `M68K_FIXUP_MEMOFFSET`. Integration/risk/study: assembly files like `entry.S` rely on these generated offsets; config branches change emitted constants.
