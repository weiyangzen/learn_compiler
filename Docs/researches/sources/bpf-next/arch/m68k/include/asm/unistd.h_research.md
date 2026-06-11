# Research: sources/bpf-next/arch/m68k/include/asm/unistd.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/unistd.h`
Purpose: kernel-side syscall feature-selection header. Key symbols: `NR_syscalls`, many `__ARCH_WANT_*` toggles. Integration/risk/study: informs generic syscall glue which legacy interfaces remain exposed on m68k.
