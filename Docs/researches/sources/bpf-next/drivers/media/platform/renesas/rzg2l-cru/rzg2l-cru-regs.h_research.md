# Research: sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-cru-regs.h

Source group: `group-002203-94bf06f6a6f9`
Grouped report: `Docs/researches/groups/group-002203-94bf06f6a6f9_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-cru-regs.h`
- Purpose: common symbolic register/bit definitions and logical register indices used by both RZ/G2L and RZ/G3E CRU variants.
- Important symbols: logical enum `rzg2l_cru_common_regs`, access helpers like `AMnMBxADDRL/H(x)`, interrupt bits (`CRUnIE_EFE`, `CRUnIE2_FSxE/FExE`), image conversion bits (`ICnMC_*`, `ICnDMR_YCMODE_UYVY`).
- Integration role: the `.regs` arrays in `rzg2l-core.c` translate enum indices to SoC-specific offsets, letting `rzg2l-video.c` stay mostly variant-agnostic.
- Risks/study notes: the enum-to-offset indirection is central; any missing entry in a SoC `.regs` table becomes a runtime WARN via `rzg2l_cru_write/read()`.
