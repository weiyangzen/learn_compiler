# Research: sources/bpf-next/tools/arch/powerpc/include/uapi/asm/bitsperlong.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/powerpc/include/uapi/asm/bitsperlong.h`
- Purpose: exposes powerpc user word size based on `__powerpc64__`.
- Important symbols and deps: `__BITS_PER_LONG` and generic bitsperlong inclusion.
- Integration/risk/study notes: trivial but ABI-relevant for imported UAPI structures.
