# Research: sources/bpf-next/include/linux/platform_data/omap-wd-timer.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/omap-wd-timer.h`
Purpose: OMAP watchdog integration hook for reset-cause reporting. Key symbols: `OMAP_MPU_WD_RST_SRC_ID_SHIFT` and `struct omap_wd_timer_platform_data { read_reset_sources }`. Integration role is normalizing SoC reset-source bits into what the watchdog driver expects. Risks/study: comments point to an architecture-specific standard format, so callback output must match that contract exactly.
