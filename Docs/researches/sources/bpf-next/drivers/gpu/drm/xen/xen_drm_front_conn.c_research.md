# Research: sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_conn.c

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_conn.c`
- Purpose: DRM connector implementation for Xen virtual outputs.
- Important symbols: `plane_formats[]` enumerates supported scanout formats; `connector_detect()` uses `pipeline->conn_connected`; `connector_get_modes()` synthesizes a single preferred mode from configured width/height at fixed 60 Hz; `xen_drm_front_conn_init()` initializes a virtual connector.
- Dependencies: DRM connector/probe helpers, videomode conversion, pipeline type from the frontend header.
- Integration role: exposes backend-configured virtual displays into DRM mode probing.
- Risks: mode generation uses a mostly zeroed `struct videomode`, so porch/sync values remain zero and pixel clock is a simplified `width*height*60`; only one mode is ever exposed.
- Study notes: hotplug behavior is logical only; there is no EDID path in this frontend.
