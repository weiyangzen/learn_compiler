# Research: sources/bpf-next/arch/powerpc/include/asm/copro.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/copro.h`
Purpose: interface for copro/nest-MMU related fault handling and SLB calculation. It exposes a tiny shared ABI struct.
Key symbols/config: `struct copro_slb`, `copro_handle_mm_fault()`, `copro_calculate_slb()`, dependency `linux/mm_types.h`.
Integration/risk/study: The visible contract suggests interaction with alternative coprocessor address-translation paths. Study alongside callers that build `copro_slb`.
