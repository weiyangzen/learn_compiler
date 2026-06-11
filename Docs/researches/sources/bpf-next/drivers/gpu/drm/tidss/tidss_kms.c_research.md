# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_kms.c

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_kms.c`
- Purpose: KMS assembly and atomic-commit policy for TIDSS.
- Important symbols/config: `tidss_atomic_commit_tail()` open-codes bridge/CRTC enable-disable ordering so OLDI/DSI style bridges can pre-enable before the CRTC; `tidss_atomic_check()` marks affected planes when plane position/z-order changes require full plane repositioning.
- Dependencies/integration: builds pipes from `drm_of_find_panel_or_bridge()`, `dispc_plane_formats()`, `tidss_plane_create()`, `tidss_crtc_create()`, and `tidss_encoder_create()`; mode config hooks use standard DRM atomic helpers.
- Risks/study notes: pipe creation is constrained by connected outputs and `feat->vid_order`; `max_width/max_height` are permissive (8096) versus hardware validation happening later in DISPC/CRTC paths.
