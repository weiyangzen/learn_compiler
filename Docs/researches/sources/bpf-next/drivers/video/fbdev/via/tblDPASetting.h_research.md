# Research: sources/bpf-next/drivers/video/fbdev/via/tblDPASetting.h

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/tblDPASetting.h`
Purpose: declares DPA clock thresholds, range enum, and exported table symbols. Important symbols: `DPA_CLK_*` frequencies, `enum DPA_RANGE`, externs for the three table arrays. Dependencies/integration: used by `vt1636.c` to choose a skew table from pixel clock. Risks/study notes: one array extern omits explicit size (`GFX_DPA_SETTING_TBL_VT3327[]`), so callers rely on range enum discipline rather than compile-time bounds.
