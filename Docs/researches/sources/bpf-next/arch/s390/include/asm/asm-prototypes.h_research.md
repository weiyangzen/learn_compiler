# Research: sources/bpf-next/arch/s390/include/asm/asm-prototypes.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/asm-prototypes.h`
Purpose/role: aggregation point for asm-visible C prototypes and compiler runtime helpers like `__ashlti3`, `__ashrti3`, and `__lshrti3`. It also pulls in arch-specific headers needed by assembly/C interface glue.

Risk/study note: the include guard is incomplete in the visible code because `_ASM_S390_PROTOTYPES_H` is tested but never defined, so repeat includes are not actually blocked here.
