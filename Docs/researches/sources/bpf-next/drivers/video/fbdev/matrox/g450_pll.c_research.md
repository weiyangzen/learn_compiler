# Research: sources/bpf-next/drivers/video/fbdev/matrox/g450_pll.c

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/g450_pll.c`
Purpose: computes/programs PLL parameters for G450/G550 pixel/system/video clocks and caches stable MNP tuples. Important symbols: `g450_mnp2f()`, `matroxfb_g450_setclk()`, `matroxfb_g450_setpll_cond()`, internal search helpers `g450_firstpll()/g450_nextpll()/g450_findworkingpll()`, and cache management. Dependencies/integration: depends on `matrox_fb_info` PLL limits/features from `matroxfb_base.h` plus DAC register I/O from `matroxfb_DAC1064.h`; exported functions are consumed by DAC/output initialization paths. Risks/study notes: algorithm is full of hardware-tuned magic thresholds, tests candidate PLLs by actually programming hardware, and falls back to “best seen” results if ideal lock stability checks fail.
