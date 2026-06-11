# Research: sources/bpf-next/arch/powerpc/include/asm/ohare.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/ohare.h`
- Purpose: register/bit definitions for the legacy O’Hare I/O controller.
- Important symbols/config: feature-control register offsets `OHARE_MBCR`/`OHARE_FCR`, feature bits for SCC/IDE/media-bay control, and canned feature masks `PBOOK_FEATURES` and `STARMAX_FEATURES`.
- Dependencies/integration: used by old PowerMac platform code managing onboard peripherals.
- Risks/study notes: comments explicitly mark several bit meanings as guesses or needing verification, so callers should be hardware-specific and conservative.
