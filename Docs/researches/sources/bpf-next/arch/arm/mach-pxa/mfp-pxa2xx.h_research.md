# Research: sources/bpf-next/arch/arm/mach-pxa/mfp-pxa2xx.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa2xx.h`
Purpose: shared encoding layer for PXA2xx pin configuration values. Key symbols/config: extra bits `MFP_DIR_*`, `MFP_LPM_CAN_WAKEUP`, `MFP_LPM_KEEP_OUTPUT`, wakeup helpers, and constructors `MFP_CFG_IN()`/`MFP_CFG_OUT()` plus GPIO default macros. Dependencies/integration: board/SoC code uses these constants; `mfp-pxa2xx.c` interprets the bit layout. Risks/study notes: unlike PXA3xx, only a subset of generic `mfp.h` bits are honored; output configs are required to specify an LPM state.
