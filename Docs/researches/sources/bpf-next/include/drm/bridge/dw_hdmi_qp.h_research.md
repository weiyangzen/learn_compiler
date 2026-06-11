# Research: sources/bpf-next/include/drm/bridge/dw_hdmi_qp.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/bridge/dw_hdmi_qp.h`
- Purpose: smaller public API for the newer DesignWare HDMI QP block, focused on platform PHY integration and bind/suspend/resume.
- Important symbols: `dw_hdmi_qp_plat_data` defines PHY ops/data, IRQ lines, reference clock rate, supported output format bitmask, and `max_bpc`. `dw_hdmi_qp_phy_ops` mirrors the older HDMI PHY interface but is reduced.
- Dependencies/integration: consumes DRM encoder and connector-status concepts plus Linux device/platform-device types. Platform code binds the controller with `dw_hdmi_qp_bind()`.
- Risks: capability fields are policy-critical but lightly typed; `supported_formats` is only documented as a `drm_output_color_format` bitmask, so callers must match enum-to-bit usage exactly. IRQ ownership boundaries are not expressed here.
- Study notes: compare with `dw_hdmi.h`; QP integration is leaner and pushes more policy into simple caps instead of large per-clock configuration tables.
