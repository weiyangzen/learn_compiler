# Research: sources/bpf-next/arch/sparc/include/asm/adi.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/adi.h`
Purpose: top-level ADI include shim. Important symbols/config: includes `adi_64.h` only for 64-bit SPARC. Dependencies: compile-time `__sparc__` and `__arch64__`. Integration role: lets shared code include `<asm/adi.h>` without directly branching on 32/64-bit. Risks/study notes: 32-bit builds effectively get an empty header.
