# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_dispc.h

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_dispc.h`
- Purpose: public DISPC interface and capability model shared by the TIDSS driver.
- Important symbols/config: `struct dispc_features`, `struct dispc_features_scaling`, `struct dispc_vid_info`, `enum dispc_vp_bus_type`, `enum dispc_dss_subrevision`, and `struct dispc_errata` define the hardware description used across probe/KMS paths; extern `dispc_*_feats` provide SoC match data.
- Dependencies/integration: exports the operational entry points used by CRTC/plane/IRQ/OLDI/PM code (`dispc_vp_*`, `dispc_plane_*`, `dispc_set_irqenable`, `dispc_init`, etc.); depends on DRM color management types and `tidss_drv.h`.
- Risks/study notes: this header is the contract boundary for the whole backend; `vid_order`, `vp_bus_type`, and scaling limits are particularly important because other files assume they are authoritative and internally consistent.
