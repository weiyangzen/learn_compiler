# Research: sources/bpf-next/drivers/gpu/drm/bridge/tda998x_drv.c

Source group: `group-001621-0350bfa6a69a`
Grouped report: `Docs/researches/groups/group-001621-0350bfa6a69a_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/tda998x_drv.c`
- Purpose: Full HDMI transmitter driver for NXP TDA998x/TDA1998x parts, including paged register access, connector creation, EDID/DDC, HPD, HDMI infoframes, audio routing, and a companion CEC device hookup.
- Important symbols/config: `struct tda998x_priv` is large because it owns HDMI-side I2C, CEC-side I2C, audio state, EDID wait paths, connector/bridge objects, and hotplug work. `REG(page, addr)` plus `set_page()` implement the paged register scheme. `tda998x_reset()`, `tda998x_bridge_mode_set()`, `tda998x_write_avi()/write_vsi()/write_aif()`, and the audio helpers (`tda998x_derive_routing()`, `tda998x_configure_audio()`) are the core behavior.
- Dependencies: Raw I2C transactions, GPIO for CEC calibration, DRM bridge/connector/EDID/infoframe helpers, `hdmi-codec`, CEC notifier/glue, timers/workqueues/waitqueues, and DT properties like `video-ports` and `audio-ports`.
- Integration role: Registers as a DRM HDMI-A bridge and, unless `NO_CONNECTOR` is requested, also creates the HDMI connector. It spawns a secondary I2C client for the integrated TDA9950-like CEC block and an `hdmi-codec` platform device for ALSA.
- Risks/study notes: Page-switched register access is mutex-protected but inherently stateful and non-atomic. EDID handling has a dedicated 100 ms HPD-delay workaround plus IRQ/poll fallback, so hotplug timing is a major quirk area. Audio support is deliberately narrow: routing is DT-driven, I2S is limited to 2 channels, and `tda998x_bridge_edid_read()` carries a FIXME around how audio capability should really be sourced.
