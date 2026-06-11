# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi4.c

Source group: `group-003492-30035d011354`
Grouped report: `Docs/researches/groups/group-003492-30035d011354_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi4.c`
- Purpose: OMAP4-family HDMI output driver, handling runtime PM, regulator/PLL/PHY bring-up, DSS manager integration, EDID/infoframe/mode control, IRQ handling for cable events, and HDMI audio registration/control.
- Uses a single global `static struct omap_hdmi hdmi`, so all state is singleton-scoped: wrapper/PLL/PHY/core blocks, audio flags, runtime/display state, lock/spinlock, and registered output.
- Power sequencing is split between `hdmi_power_on_core()`/`hdmi_power_off_core()` and full display setup in `hdmi_power_on_full()`/`hdmi_power_off_full()`. Full enable selects HDMI clock source in DSS, computes/programs PLL, configures PHY/core, disables DISPC gamma, sets timings, starts wrapper video, and enables the manager.
- IRQ handling is narrow and hotplug-focused: `hdmi_irq_handler()` reacts to connect/disconnect combinations by power-cycling PHY state and re-enabling link detection.
- Integration role: `hdmi_ops` exposes connect/disconnect, enable/disable, timing access, EDID read, AVI infoframe, and HDMI/DVI mode selection through `omap_dss_device`.
- Audio is bridged via a child `omap-hdmi-audio` platform device. `hdmi_audio_*` callbacks enforce that audio only runs when HDMI mode and display state allow it, and preserve/reapply audio config across display enable.
- OF support is minimal and lane-oriented: `hdmi_probe_of()` reads endpoint lane mapping through `hdmi_parse_lanes_of()`.
- Risks: global singleton means no multi-instance isolation; several failure paths collapse to `-EIO`; audio state is split across mutex and spinlock domains and depends on careful display/audio sequencing; the driver assumes helper blocks such as `hdmi4_core_*` and PLL/PHY helpers behave correctly.
- Study notes: this file is much smaller than `dsi.c`; the main value is understanding how HDMI output plugs into DSS manager/timing/clock services and how audio lifecycle is tied to display lifecycle.
