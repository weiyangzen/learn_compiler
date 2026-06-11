# Research: sources/bpf-next/arch/powerpc/include/asm/elfnote.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/elfnote.h`
Purpose: defines PowerPC-specific ELF note types. Currently only the kernel capabilities bitmap note is named.
Key symbols/config: `PPC_ELFNOTE_CAPABILITIES`.
Integration/risk/study: Small but tooling-visible; note consumers must understand the bitmap desc format defined elsewhere.
