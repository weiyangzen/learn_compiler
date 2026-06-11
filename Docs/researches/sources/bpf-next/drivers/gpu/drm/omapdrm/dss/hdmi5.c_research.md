# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi5.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi5.c`
Top-level OMAP5/DRA7 HDMI platform driver tying runtime PM, regulator, PLL, PHY, wrapper, DRM bridge, EDID/DDC, and HDMI audio together. Important paths are `hdmi_power_on_full()`/`hdmi_power_off_full()`, `hdmi_irq_handler()` for cable events, bridge callbacks for mode set/enable/disable/EDID, and audio callbacks/registration via `omap-hdmi-audio`. It depends on DSS manager helpers, `hdmi5_core.*`, `hdmi_wp_*`, PLL/PHY helpers, DRM atomic/EDID helpers, DT graph, and runtime PM; integration role is the central orchestrator for HDMI output enablement. Risks: many sequencing dependencies across regulator/PM/PLL/PHY/core/audio state, mixed mutex/spinlock concurrency, and some error paths collapse to `-EIO`, hiding finer failure causes.
