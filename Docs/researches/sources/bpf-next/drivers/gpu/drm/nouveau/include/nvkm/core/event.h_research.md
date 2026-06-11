# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/event.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/event.h`
Shared event/notification framework. `struct nvkm_event` tracks type/index reference counts plus notification lists; `nvkm_event_ntfy` represents a callback registration with allow/block state; exported APIs manage init/fini, add/del, validate, and user-event bridges (`nvkm_uevent_*`). It depends on `nvkm_subdev`, locking primitives, and object/oclass forward decls; integration role is core async signaling across subdevices. Risks are lock ordering and refcount/list synchronization, explicitly called out by the per-instance lockdep-class comment.
