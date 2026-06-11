# Research: sources/bpf-next/arch/xtensa/include/asm/Kbuild

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/Kbuild`
Purpose: declares generated and generic-exported asm headers for Xtensa.
Key pieces: generated `syscall_table.h`; generic fallbacks for extable, spinlocks, user, text patching, etc.
Integration/risk/study: useful for seeing which asm interfaces are Xtensa-specific versus inherited from generic implementations.
