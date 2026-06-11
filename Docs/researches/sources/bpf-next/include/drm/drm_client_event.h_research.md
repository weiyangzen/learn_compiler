# Research: sources/bpf-next/include/drm/drm_client_event.h

Source group: `group-003716-667ffd2f65d2`
Grouped report: `Docs/researches/groups/group-003716-667ffd2f65d2_research.md`

## `sources/bpf-next/include/drm/drm_client_event.h`
- Purpose: conditional event-dispatch API from DRM core into registered DRM clients.
- Important symbols: `drm_client_dev_unregister()`, `drm_client_dev_hotplug()`, `drm_client_dev_restore()`, `drm_client_dev_suspend()`, `drm_client_dev_resume()`, with stubbed no-op inline versions when `CONFIG_DRM_CLIENT` is disabled.
- Dependencies: only `linux/types.h` and `struct drm_device`.
- Integration role: lets generic DRM code raise lifecycle and hotplug events without open-coding `#ifdef CONFIG_DRM_CLIENT` everywhere.
- Risks: behavior is compile-time optional. Callers get silent no-ops when the config is off, so relying on side effects unconditionally would be wrong.
- Study notes: a classic config-gated facade header; useful to trace where client support is truly optional in the subsystem.
