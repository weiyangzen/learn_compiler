# Research: sources/bpf-next/drivers/video/fbdev/via/tblDPASetting.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/tblDPASetting.c`
Purpose: static per-chip DPA/skew tuning tables for graphics output drive strength across clock ranges. Important symbols: `GFX_DPA_SETTING_TBL_VT3324`, `_VT3327`, `_VT3364`, each indexed by `enum DPA_RANGE` and carrying register-driving values for DVP/DFP paths. Dependencies/integration: consumed by VT1636 skew-patch functions in `vt1636.c` through `viafb_set_dpa_gfx()`. Risks/study notes: pure data file; correctness depends on external interpretation of each field order, which is only documented in comments, so matching table columns to `struct GFX_DPA_SETTING` definition in unseen headers is important.
