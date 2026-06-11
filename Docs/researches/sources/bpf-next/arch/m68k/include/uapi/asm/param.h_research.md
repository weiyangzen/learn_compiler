# Research: sources/bpf-next/arch/m68k/include/uapi/asm/param.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/uapi/asm/param.h`
Purpose: userspace page-size constant selection. Key symbols: `EXEC_PAGESIZE` is `4096` on uClinux, otherwise `8192`. Integration/risk/study: visible ABI difference between MMU and NOMMU configurations.
