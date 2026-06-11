# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_hdmi.c

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_hdmi.c`
- Purpose: full Exynos HDMI encoder/connector/PHY driver, including mode validation, EDID/DDC, PHY programming, HDMI/DVI infoframes, CEC notifier hookup, and HDMI audio codec integration.
- Important symbols/config: `hdmi_context` is the core state object; `hdmi_driver_data` selects variant behavior (`HDMI_TYPE13/14`, APB PHY vs I2C PHY, sysreg use, clock gate/mux lists, PHY config tables); `hdmiphy_*_configs[]` are hardcoded per-pixel-clock PHY programming blobs.
- Integration: component-bound DRM encoder/connector for `EXYNOS_DISPLAY_TYPE_HDMI`; uses `pipe_clk.enable` callback (`hdmiphy_clk_enable`) so upstream CRTC code can sequence PHY power with mixer shutdown/startup; optional external DRM bridge attachment via OF graph; CEC notifier and `hdmi-codec` platform device provide side integrations.
- Dependencies: heavy use of DRM connector/EDID/infoframe helpers, GPIO HPD IRQ debounce, clocks/regulators/runtime PM, syscon regmaps, DDC I2C, optional PHY I2C client or MMIO PHY, and register macros from `regs-hdmi.h`.
- Risks/study notes: disable sequencing is intentionally split across HDMI and mixer paths, so reasoning about poweroff requires both files; `hdmi_clk_set_parents()` logs errors but keeps iterating, which can leave partial clock-parent state; supported modes are limited to those with an exact PHY config entry; variant tables and hardcoded blobs are the critical hardware-knowledge center.
