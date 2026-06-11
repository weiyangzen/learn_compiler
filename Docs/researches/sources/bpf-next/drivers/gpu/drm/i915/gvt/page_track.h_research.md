# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/page_track.h

Source group: `group-001687-8ac20433e6e2`
Grouped report: `Docs/researches/groups/group-001687-8ac20433e6e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/page_track.h`
Purpose: page-tracking API and per-page tracking record type.

Important symbols/configuration: `gvt_page_track_handler_t`, `struct intel_vgpu_page_track`, and register/enable/disable/handler prototypes.

Dependencies/integration: used by GVT memory-management code that wants to observe guest writes to specific GFNs.

Risks: handler signature uses `int bytes` in the typedef while the public dispatcher uses `unsigned int bytes`; callers need to stay sane on size values.

Study notes: concise header; the key idea is that “tracked” means KVM write-protected plus a registered callback.
