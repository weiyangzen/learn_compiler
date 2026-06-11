# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi_wp.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi_wp.c`
Programs the HDMI wrapper block: IRQ ack/mask, PHY/PLL power commands, video start/stop and timing/format/interface setup, audio DMA/format control, and wrapper init. Key functions are `hdmi_wp_set_phy_pwr()`, `hdmi_wp_set_pll_pwr()`, `hdmi_wp_video_config_*()`, `hdmi_wp_audio_config_*()`, and `hdmi_wp_init()`. Depends on `hdmi.h` register macros, `hdmi_wait_for_bit_change()`, and platform resources; integration role is the bridge between DSS/PHY/core code and wrapper registers. Risks: power commands rely on synchronous status polling, `video_stop()` waits for frame-done with a coarse sleep loop, and timing programming differs by wrapper version.
