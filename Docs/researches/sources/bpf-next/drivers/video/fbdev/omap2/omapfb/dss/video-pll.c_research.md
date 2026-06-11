# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/video-pll.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/video-pll.c`
- Purpose: DRA7 video PLL front-end wrapping generic DSS PLL code with SCP clock/power sequencing and resource lookup for `pll1`/`pll2`.
- Important symbols: `struct dss_video_pll`, `dss_video_pll_init()/uninit()`, `dss_video_pll_enable()/disable()`, helper power/SCP-clock functions, and `dss_dra7_video_pll_hw`.
- Dependencies: generic `pll.c` framework, DSS runtime and control helpers, platform resources, per-PLL input clocks, optional regulator.
- Integration role: exposes non-HDMI video PLLs as `struct dss_pll` instances for other DSS display paths.
- Risks: hardcoded resource/clock name arrays indexed by `id`; DRA7 power-on waits with fixed `msleep(1)` because status is unreliable; no explicit guard against invalid `id` in this subset.
- Study notes: unlike HDMI PLL, this uses generic type-A PLL config writer and SoC clock-control registers external to the PLL register block.
