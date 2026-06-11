# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_vpp.h

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_vpp.h`
Purpose: small VPP API/constant header. Important symbols: mux selector values (`MESON_VIU_VPP_MUX_*`) and prototypes for muxing, interlace scaler control, and init. Dependencies/integration: imported by VENC and other Meson pipeline code. Risks/study notes: the interlace-scaler prototypes are declared here but their implementation is not visible in this subset, so this file is mainly useful for understanding routing constants.
