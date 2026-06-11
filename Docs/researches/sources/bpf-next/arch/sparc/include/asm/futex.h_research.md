# Research: sources/bpf-next/arch/sparc/include/asm/futex.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/futex.h`
Purpose: dispatcher to SPARC32 or SPARC64 futex helpers. Important symbols/config: includes `futex_64.h` or `_32.h`. Dependencies: target width. Integration role: public futex include path. Risks/study notes: only SPARC64 has custom atomic inline logic here.
