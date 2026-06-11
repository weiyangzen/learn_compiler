# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/uevent.c

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/uevent.c`
- Purpose: generic user-event object that exposes block/allow controls and bridges NVKM event notifications into client callbacks or default client event delivery.
- Important symbols: local `struct nvkm_uevent` stores parent object, callback, wait flag, notification node, and `allowed` state; `nvkm_uevent_mthd()` handles `NVIF_EVENT_V0_ALLOW/BLOCK`; `nvkm_uevent_add()` attaches to an `nvkm_event`; `nvkm_uevent_ntfy()` dispatches to a custom callback or `client->event()`.
- Dependencies/integration: depends on `core/event.h`, `core/client.h`, `nvif/if000e.h`, and the parent object’s `func->uevent` constructor hook. It is the object-side wrapper around lower-level `nvkm_event_ntfy_*` primitives.
- Risks/study notes: `nvkm_uevent_new()` validates only version 0 and forwards the remainder of the payload to `parent->func->uevent`; ABI mismatches here surface as `-ENOSYS`. `allowed` is mirrored in both `atomic_t` and notifier block state, so reinit/fini ordering matters.
