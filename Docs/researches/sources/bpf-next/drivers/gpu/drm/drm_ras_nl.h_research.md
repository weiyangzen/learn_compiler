# Research: sources/bpf-next/drivers/gpu/drm/drm_ras_nl.h

Source group: `group-001636-8f58b2d95908`
Grouped report: `Docs/researches/groups/group-001636-8f58b2d95908_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_ras_nl.h`
- Purpose: generated internal header exposing the DRM RAS netlink handlers and family object.
- Important symbols: prototypes for `drm_ras_nl_list_nodes_dumpit()`, `drm_ras_nl_get_error_counter_doit()`, `..._dumpit()`, and `extern struct genl_family drm_ras_nl_family`.
- Dependencies/integration/risks: included by the RAS core and family registration unit; also includes netlink/genetlink and UAPI DRM RAS definitions. Risk is low; it is ABI-plumbing, not algorithmic code.
