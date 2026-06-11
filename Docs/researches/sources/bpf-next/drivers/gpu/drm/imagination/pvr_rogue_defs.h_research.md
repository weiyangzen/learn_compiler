# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_defs.h

Source group: `group-001699-e34e595d1199`
Grouped report: `Docs/researches/groups/group-001699-e34e595d1199_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_defs.h`
- Purpose: shared Rogue-wide constants and helper macros layered on top of the broader core register definition set from `pvr_rogue_cr_defs.h`.
- Important symbols: firmware/OS/thread constants (`ROGUE_FW_MAX_NUM_OS`, host/guest OS IDs), clock/reset presets (`ROGUE_CR_CLK_CTRL*_ALL_*`, `ROGUE_S7_SOFT_RESET_*`), MMU page sizing/alignment macros, unit-count helpers (`ROGUE_REQ_NUM_DUSTS/PHANTOMS/...`), CAT base address calculators, and hardware sizing limits for shared/local registers.
- Dependencies/integration: depends on `pvr_rogue_cr_defs.h` for register masks/offsets and `linux/bits.h` for `BIT`; this file provides the numeric policy used by FWIF structures and low-level GPU init/reset logic.
- Risks/study notes: many macros encode hardware topology assumptions directly, especially cluster-to-unit rounding and page alignments; anything changing BVNC-specific topology or reset sequencing must stay consistent with the referenced CR bit definitions.
