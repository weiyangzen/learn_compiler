# Research: sources/bpf-next/arch/mips/include/asm/break.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/break.h`
Purpose: internal kernel break-code definitions layered on top of UAPI break codes. Key symbols: `BRK_KDB`, `BRK_MEMU`, `BRK_KPROBE_BP`, `BRK_KPROBE_SSTEPBP`, `BRK_MULOVF`. Integration: consumed by debugging, emulation, and probing subsystems. Study note: header explicitly forbids direct inclusion of the UAPI file.
