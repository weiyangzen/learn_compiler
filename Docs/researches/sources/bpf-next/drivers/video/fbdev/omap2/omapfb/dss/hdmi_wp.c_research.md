# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi_wp.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi_wp.c`
- Purpose: HDMI wrapper (WP) accessors for IRQ control, PLL/PHY power state, video timing/format registers, audio DMA/audio enable, and resource mapping.
- Important symbols: `hdmi_wp_set_phy_pwr()`, `hdmi_wp_set_pll_pwr()`, `hdmi_wp_video_config_*()`, `hdmi_wp_audio_config_*()`, `hdmi_wp_init()`, `hdmi_wp_get_audio_dma_addr()`.
- Dependencies: shared HDMI/DSS helpers, `omapdss_get_version()` for OMAP4-only audio bits, platform resources.
- Integration role: middle layer between the top-level HDMI drivers and core/PHY/PLL blocks; core files program HDMI internals while this file programs the wrapper transport interface.
- Risks: video stop waits up to ~1s for `FRAME_DONE` and only logs if absent; some power-state helpers rely on `hdmi_wait_for_bit_change()` equality semantics; audio format fields differ by SoC generation.
- Study notes: wrapper timing setup uses raw porch/pulse widths from `hdmi_config`; `hdmi_wp_init_vid_fmt_timings()` halves `y_res` for interlace before programming wrapper size.
