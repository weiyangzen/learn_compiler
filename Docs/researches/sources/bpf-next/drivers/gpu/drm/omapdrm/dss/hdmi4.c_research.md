# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi4.c

Source group: `group-001756-cfb12d76b6bf`
Grouped report: `Docs/researches/groups/group-001756-cfb12d76b6bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi4.c`
- Purpose: OMAP4 HDMI output driver implementing runtime power control, IRQ handling, DRM bridge ops, HDMI audio platform-device glue, component bind/unbind, and probe/remove.
- Important symbols: `hdmi_power_on_core`, `hdmi_power_on_full`, `hdmi_irq_handler`, bridge ops (`hdmi4_bridge_*`), audio callbacks (`hdmi_audio_*`), `hdmi_audio_register`, `hdmi4_bind`, `hdmi4_probe`, and `omapdss_hdmi4hw_driver`.
- Dependencies: HDMI wrapper/core/CEC helpers, DSS clock/manager APIs, runtime PM/regulator/IRQ APIs, DRM atomic/EDID helpers, and the OMAP HDMI audio sidecar driver.
- Integration role: top-level orchestration layer for HDMI. It converts DRM enable/mode-set events into PLL/PHY/core programming and manager enablement, and exposes EDID/HPD/audio/CEC behavior.
- Risks: power sequencing spans regulator, PM runtime, PLL, PHY, and manager state; failures unwind through several layers. Audio and display state are partially split across mutex and spinlock domains. HPD IRQ handler contains recovery logic for simultaneous connect/disconnect.
- Study notes: follow bridge enable/disable first; that path shows the real operational ordering. EDID read is special because it can temporarily power the core without fully enabling display output.
