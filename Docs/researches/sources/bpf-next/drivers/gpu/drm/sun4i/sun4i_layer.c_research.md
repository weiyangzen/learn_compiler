# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_layer.c

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_layer.c`
Purpose: DE1 plane/layer implementation, handling atomic plane state lifecycle and deciding whether a plane is serviced directly by the backend or via the frontend conversion/scaling block. Important paths are `sun4i_backend_layer_atomic_update()`/`_disable()`, the custom state copy/reset helpers, and format/modifier exposure via `sun4i_layer_format_mod_supported()`.
Dependencies/integration: talks to `sun4i_backend` and optional `sun4i_frontend`, then exposes planes to the engine/CRTC layer. Risks/study notes: frontend use is tracked only by a boolean in plane state and teardown is deferred via a backend flag; supported formats split between backend-only and frontend-assisted paths, so study both arrays and the frontend format helpers together.
