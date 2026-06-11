# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdmi.c

Source group: `group-001662-7da9d058e519`
Grouped report: `Docs/researches/groups/group-001662-7da9d058e519_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdmi.c`
- Purpose: main HDMI connector/encoder implementation for i915. Visible code spans infoframe programming across generations, HDMI mode validation/configuration, HDMI/dual-mode EDID detection, scrambling/audio/colorspace decisions, DSC helper math, connector registration, and the HDMI-side HDCP shim.
- Important symbols/configuration: generation-specific infoframe backends (`g4x_*`, `ibx_*`, `cpt_*`, `vlv_*`, `hsw_*`) are selected by `intel_infoframe_init()`. HDMI state computation centers on `intel_hdmi_compute_config()`, which derives sink/output format, BPC, TMDS clock, scrambling, audio, VRR, and AVI/SPD/vendor/DRM/GCP infoframes. The local `intel_hdmi_hdcp_shim` wires HDMI DDC-based HDCP 1.4/2.2 access into `intel_hdcp.c`.
- Dependencies: DRM HDMI/EDID/SCDC helpers, CEC notifier, GMBUS/I2C, display register accessors, platform capability helpers, audio/link-bandwidth/pfit/VRR modules, and HDCP register/core headers.
- Integration role: this file is the HDMI transport endpoint for the display stack. It creates the connector, attaches properties, computes atomic mode state, programs HDMI packets, manages EDID/hotplug state, and invokes `intel_hdcp_init()` when HDCP is supported.
- HDCP-specific notes: `intel_hdmi_hdcp_read()/write()` provide DDC register transactions; HDCP1 callbacks cover An/Aksv, BKSV, BSTATUS, repeater/KSV/V' access, signalling toggles, and Ri' link checks; HDCP2 callbacks implement message polling via RXSTATUS, message read/write windows, capability detection, and 2.2 link-status interpretation.
- Risks and study notes: the file mixes broad HDMI pipeline logic with HDCP transport code, so call-path boundaries matter; platform-specific DDC pin selection and TMDS clock holes are easy sources of mode failures; infoframe programming depends on per-generation register quirks and write ordering; HDCP2 HDMI message timing is spec-driven via `get_hdcp2_msg_timeout()` and may be fragile around sink behavior.
