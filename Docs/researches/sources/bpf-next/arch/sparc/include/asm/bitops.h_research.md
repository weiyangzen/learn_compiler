# Research: sources/bpf-next/arch/sparc/include/asm/bitops.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/bitops.h`
Purpose: dispatcher to 32-bit or 64-bit bit-operations header. Important symbols/config: includes `bitops_64.h` or `bitops_32.h`. Dependencies: target architecture width. Integration role: standard include path. Risks/study notes: API surface differs between inline 32-bit wrappers and mostly declared 64-bit routines.
