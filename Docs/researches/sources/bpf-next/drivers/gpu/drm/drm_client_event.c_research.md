# Research: sources/bpf-next/drivers/gpu/drm/drm_client_event.c

Source group: `group-001627-98ed060ed774`
Grouped report: `Docs/researches/groups/group-001627-98ed060ed774_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_client_event.c`
- Purpose: device-wide event fanout for DRM internal clients, handling unregister, hotplug, restore, suspend, resume, and optional debugfs listing.
- Important symbols/configuration: `drm_client_dev_unregister()` removes every client from `dev->clientlist` and calls `funcs->unregister` or `drm_client_release()`; `drm_client_dev_hotplug()` skips non-modeset devices and devices with zero connectors, then calls the internal `drm_client_hotplug()` on each client.
- Client state handling: `drm_client_hotplug()` suppresses callbacks once `hotplug_failed` is set, defers work via `hotplug_pending` while suspended, and clears pending before invoking `funcs->hotplug`; `drm_client_dev_restore()` lets the first client returning `0` claim restore responsibility; suspend/resume flip `client->suspended` and call optional hooks.
- Dependencies/integration role: hangs off `dev->clientlist_mutex`, `drm_core_check_feature()`, and optional debugfs registration. This is the coordination layer between device lifecycle/hotplug events and kernel clients.
- Risks/study notes: a nonzero hotplug return permanently sets `hotplug_failed` in visible code; restore is first-success-wins; suspend/resume logic assumes client callbacks are idempotent enough to be driven from device-wide iteration.
