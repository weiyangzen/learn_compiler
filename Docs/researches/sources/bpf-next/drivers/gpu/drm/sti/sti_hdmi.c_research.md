# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_hdmi.c

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_hdmi.c`
Main HDMI controller driver. It manages IRQs, hotplug state, EDID/DDC, AVI/audio/vendor infoframes, audio codec registration, connector property `colorspace`, and bridge enable/disable. `sti_hdmi_pre_enable()` enables pixel/TMDS/PHY clocks, starts the PHY, programs active area/config, enables interrupts, emits infoframes, optionally configures audio, then performs a software reset handshake using `wait_event`. `hdmi_audio_configure()` writes `N` and audio channel-valid bits and reissues the audio infoframe. Bind finds a TMDS encoder, creates an HDMI-A connector with DDC, attaches audio codec support, initializes CEC notifier state, and enables default interrupts. Dependencies: the companion PHY ops, VTG coordinate helpers, DRM EDID helpers, `sound/hdmi-codec`, CEC notifier, I2C DDC. Risks: several enable paths log errors without unwinding earlier steps; audio assumes non-coherent clock mode; infoframe register packing is manual and hardware-layout-specific.
