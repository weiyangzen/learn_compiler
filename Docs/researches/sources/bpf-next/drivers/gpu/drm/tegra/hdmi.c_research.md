# Research: sources/bpf-next/drivers/gpu/drm/tegra/hdmi.c

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/hdmi.c`
- Purpose: full Tegra HDMI output driver: connector/encoder setup, TMDS PHY programming, HDMI infoframes, audio configuration for SPDIF/HDA, debugfs register dump, hotplug/audio IRQ handling, runtime PM, and SoC-specific signal tuning.
- Important symbols: large `tegra_hdmi` state struct; audio helpers `tegra_hdmi_get_audio_config()`, `tegra_hdmi_setup_audio()`, `tegra_hdmi_reconfigure_audio()`; infoframe helpers; encoder hooks `tegra_hdmi_encoder_enable()/disable()/atomic_check()`; probe/init/runtime PM; IRQ handler `tegra_hdmi_irq()`.
- Dependencies/integration: ties together host1x client lifecycle, `tegra_output`, display controller programming (`tegra_dc_*`), regulators, clocks/resets, OPP, HDMI codec platform device for non-HDA SoCs, HDA parser, EDID/ELD, DRM connector/bridge paths, and many register definitions from `hdmi.h`.
- Risks/study notes: audio and display paths are serialized with `audio_lock` plus IRQ masking, which is crucial because the IRQ can reprogram audio live. The fixed-point search in `tegra_hdmi_get_audio_config()` is sensitive logic worth studying. There are multiple SoC register-layout branches (`has_hda`, `has_hbr`, `has_sor_io_peak_current`), so any change must preserve per-generation behavior.
- Study focus: enable sequence programs DC timing, SOR PLL/power, TMDS drive tables, infoframes, and audio in a tightly ordered path; that order is part of the hardware contract.
