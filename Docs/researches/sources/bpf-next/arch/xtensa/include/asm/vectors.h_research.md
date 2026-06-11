# Research: sources/bpf-next/arch/xtensa/include/asm/vectors.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/vectors.h`
Purpose: computes kernel/vector virtual addresses across MMU variants. Key symbols: `KERNELOFFSET`, `VECBASE_VADDR`, `*_VECTOR_VADDR`, and `#undef` of stale `XCHAL_*` vector constants under VECBASE/MMU v3. Integration role: startup/vector placement code gets canonical addresses here. Risks/study notes: VECBASE/MMU combinations materially change address interpretation.
