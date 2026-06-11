# Research: sources/bpf-next/include/drm/display/drm_dp_tunnel.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_dp_tunnel.h`
- Purpose: optional helper API for DP tunneling bandwidth management and atomic accounting, compiled in under `CONFIG_DRM_DISPLAY_DP_TUNNEL`.
- Important symbols: ref wrapper `drm_dp_tunnel_ref`, runtime APIs for detect/destroy/update/IRQ handling/BW allocation, query helpers for max DPRX rate/lane count/available BW, and atomic helpers to set per-stream bandwidth and validate state. The disabled-config branch returns `-EOPNOTSUPP`, `ERR_PTR(-EOPNOTSUPP)`, or trivial defaults.
- Dependencies/integration: interacts with `drm_dp_aux`, DRM device, DRM atomic state, and an opaque tunnel manager/state implementation outside this header.
- Risks: callers must handle both compile-time stubs and runtime detection failure. Reference management is explicit; forgetting `drm_dp_tunnel_ref_put()` would leak tracker state in enabled builds.
- Study notes: the API suggests DP tunnel bandwidth is managed like another DRM private atomic resource, parallel to MST but distinct from it.
