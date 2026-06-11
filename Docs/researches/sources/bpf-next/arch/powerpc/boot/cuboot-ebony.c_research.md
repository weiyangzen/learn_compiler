# Research: sources/bpf-next/arch/powerpc/boot/cuboot-ebony.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/cuboot-ebony.c`
Purpose: Ebony wrapper on top of shared 44x support. Key symbols: `platform_init()` copies `bd` then calls `ebony_init()` with two MAC addresses. Dependencies: `44x.h` shared board init, `ppcboot.h`. Role: thin adapter from old U-Boot board info to common Ebony boot logic. Risks/study: all fixup behavior lives outside this file.
