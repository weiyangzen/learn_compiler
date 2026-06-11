# Research: sources/bpf-next/arch/powerpc/include/asm/edac.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/edac.h`
Purpose: powerpc EDAC software scrub primitive that atomically rereads and rewrites memory words to trigger ECC correction. Implemented as an ll/sc loop.
Key symbols/config: `edac_atomic_scrub(void *va, u32 size)`.
Integration/risk/study: Small but concurrency-sensitive; it is explicitly designed to be interrupt/DMA/SMP safe by using `lwarx/stwcx.` on each word.
