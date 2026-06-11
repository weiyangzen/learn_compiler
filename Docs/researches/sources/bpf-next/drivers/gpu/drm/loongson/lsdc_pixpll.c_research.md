# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_pixpll.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_pixpll.c`
Purpose: pixel-PLL implementation per display pipe, including a lookup table for common clocks, brute-force parameter search, MMIO register programming, lock polling, and runtime rate reporting. Important symbols are `pixpll_parms_table`, `lsdc_pixel_pll_compute`, `lsdc_pixpll_update`, `lsdc_pixpll_get_freq`, and `lsdc_pixpll_init()`. Study notes: this file is a self-contained clock solver/programmer and a key dependency of CRTC atomic checks; the fallback search enforces simple PLL bounds and returns the closest value under a 1 MHz tolerance.
