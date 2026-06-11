# Research: sources/bpf-next/include/drm/drm_file.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_file.h`
Defines DRM per-open-file state: minor typing, `drm_minor`, event container `drm_pending_event`, and the large `drm_file` structure with authentication/mastering flags, handle tables, syncobj table, framebuffer/blob lists, event queues, PRIME caches, and client naming/debugfs state. It also declares open/read/release/poll/event APIs and fdinfo/memory-stats helpers. Dependencies include UAPI types, PRIME, xarray/idr, completions, and file/kernel object types. This header is the userspace-session boundary; risks are lifetime/locking around master transitions, event queue cleanup on close, and capability flag interpretation (`atomic`, `universal_planes`, writeback, cursor virtualization).
