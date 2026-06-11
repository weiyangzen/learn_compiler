# Research: sources/bpf-next/drivers/gpu/drm/i915/display/g4x_hdmi.c

Source group: `group-001645-a16cea71a28b`
Grouped report: `Docs/researches/groups/group-001645-a16cea71a28b_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/g4x_hdmi.c`
- Purpose: HDMI support for the same pre-DDI platform family as `g4x_dp.c`, including mode preparation, infoframes/audio, hotplug, port enable/disable sequencing, and encoder setup.
- Important symbols/configuration: `intel_hdmi_prepare()`, `g4x_compute_has_hdmi_sink()`, `g4x_hdmi_compute_config()`, `intel_hdmi_get_config()`, platform-specific enable paths (`g4x`, `ibx`, `cpt`, `vlv`, `chv`), audio enable/disable helpers, `g4x_hdmi_connector_atomic_check()`, and `g4x_hdmi_init()`.
- Dependencies: HDMI/SDVO register helpers, audio codec hooks, atomic state helpers, hotplug, infoframe programming, PHY setup for VLV/CHV, and dual-mode DP++ TMDS switching.
- Integration role: creates and wires an HDMI encoder/connector, selecting different sequences for GMCH, IBX/CPT PCH split, and VLV/CHV PHY-backed platforms.
- Risks: many platform-specific workarounds are sequence-sensitive; on `g4x` only one HDMI port can send infoframes/audio at once, so connector atomic check forcibly broadens the atomic state; some disable hooks are split between `disable` and `post_disable`, depending on PCH generation.
- Study notes: the `g4x` single-HDMI-infoframe limitation is the most non-obvious policy in this file and drives both compute-time sink selection and atomic-state expansion.
