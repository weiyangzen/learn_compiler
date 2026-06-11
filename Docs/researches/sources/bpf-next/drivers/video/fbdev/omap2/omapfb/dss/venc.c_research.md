# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/venc.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/venc.c`
- Purpose: analog TV encoder (VENC) driver for PAL/NTSC composite or S-video output, including power/runtime PM, DT parsing, WSS handling, and output registration.
- Important symbols: large VENC register list, static `venc_config_pal_trm` / `venc_config_ntsc_trm`, `venc_power_on()/off()`, `venc_set_wss()/get_wss()`, `venc_probe_of()`, component bind/unbind.
- Dependencies: runtime PM, regulator, optional `tv_dac_clk`, DSS manager APIs, OF graph, debugfs dump support.
- Integration role: programs VENC timing/register templates and exposes `omapdss_atv_ops` to higher layers for legacy TV-out.
- Risks: only exact PAL/NTSC timing structs are accepted (`memcmp`-based); DT parse error path returns `0` after logging in `venc_probe_of()`; global singleton again prevents multi-instance handling.
- Study notes: output mode selection depends on DT `ti,channels` and optional polarity inversion; WSS data is inverted because `VENC_L21_WC_CTL:INV=1`.
