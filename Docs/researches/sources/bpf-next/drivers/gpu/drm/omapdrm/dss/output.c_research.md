# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/output.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/output.c`
Generic output glue between OF graph endpoints, DRM bridges/panels, and DSS manager helpers. `omapdss_device_init_output()` discovers the remote sink, optionally wraps panels with `drm_panel_bridge_add()`, and stitches a local bridge in front; the rest of the file forwards timing/enable/framedone calls into CRTC-side DSS manager hooks. Depends on OF graph, DRM bridge/panel APIs, and `omapdss.h`; integration role is the common output registration path reused by HDMI/SDI/VENC. Risk: bridge/panel ownership is subtle, especially cleanup of panel bridges and `-EPROBE_DEFER` handling.
