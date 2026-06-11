# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/omapdss.h

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/omapdss.h`
Core OMAP DSS public header for this DRM subdriver. It defines display/channel/output enums, overlay/manager config structs, `omap_dss_device`, and the exported manager/CRTC/DSS helper APIs used across output drivers and the DRM core. Dependencies are DRM core types, `videomode`, and Linux device/list headers; integration role is the shared interface joining DSS hardware blocks, output drivers, and the OMAP DRM KMS code. Study note: this header is the architectural map for the subsystem; most cross-file relationships in this manifest flow through these types/functions.
