# Research: sources/bpf-next/arch/arm/mach-sa1100/include/mach/assabet.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/assabet.h`
Board-specific Assabet/Neponset definitions for SCR/BCR/BSR bits, GPIO aliases, and helpers to mutate the Board Control Register. Key symbols are `SCR_value`, `machine_has_neponset()`, `ASSABET_BCR_frob()`, and direct volatile mappings at `0xf1000000`; study the overlapping bit definitions (`CF_RST` vs `NGFX_RST`) and active-low comments carefully because misread polarity would change real hardware state.
