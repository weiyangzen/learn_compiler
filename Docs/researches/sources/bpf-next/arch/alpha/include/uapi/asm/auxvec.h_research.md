# Research: sources/bpf-next/arch/alpha/include/uapi/asm/auxvec.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/auxvec.h`
Purpose: Alpha-specific auxvec keys. Key symbols: `AT_L1I_CACHESHAPE`..`AT_L3_CACHESHAPE`, `AT_VECTOR_SIZE_ARCH`. Role: user ABI for exposing cache topology to the dynamic loader/userspace. Risks/study: `AT_VECTOR_SIZE_ARCH` must stay in sync with kernel `ARCH_DLINFO`.
