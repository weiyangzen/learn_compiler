# Research: sources/bpf-next/arch/arm/mach-omap2/wd_timer.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/wd_timer.c`
Purpose: OMAP2+ watchdog disable/reset helpers that compensate for the watchdog re-arming after OCP softreset on older SoCs. Important symbols are `omap2_wd_timer_disable()` and `omap2_wd_timer_reset()`, using raw SPR/WPS register sequencing plus `omap_hwmod_softreset()`/status polling. Integration role: board/hwmod init path helper for safe watchdog module reset. Risks/study: assumes specific register semantics and that `omap_hwmod` class metadata is populated correctly; mis-sequencing can reboot the system.
