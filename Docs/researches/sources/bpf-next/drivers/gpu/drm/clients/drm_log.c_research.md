# Research: sources/bpf-next/drivers/gpu/drm/clients/drm_log.c

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/clients/drm_log.c`
- Purpose: implements a simple DRM-backed boot logger client that registers a console and renders kernel messages into dumb framebuffers.
- Important symbols/config: module param `scale` controls integer glyph scaling; `struct drm_log` owns a DRM client, console, lock, and per-scanout buffers; `drm_log_init_client()` probes modesets, creates per-CRTC scanouts with formats convertible from XRGB8888, commits them, and later `drm_log_write_thread()` draws wrapped log lines with timestamp-prefix coloring.
- Dependencies/integration/risk/study notes: depends on console/nbcon infrastructure, DRM client buffer APIs, font helpers, drawing helpers, and internal DRM master acquisition; integration role is selected by `drm_client_setup()` when `active=log`; risks are memory/per-scanout cost, limited format support, wrapping/line-clearing behavior rather than scrolling, and dependence on internal DRM master ownership at write time.
