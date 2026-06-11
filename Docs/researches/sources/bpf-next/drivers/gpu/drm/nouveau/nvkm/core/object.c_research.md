# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/object.c

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/object.c`
- Purpose: core NVKM object lifecycle and dispatch layer, including object lookup, RB-tree insertion/removal, method forwarding, and parent/child init-fini-destroy ordering.
- Important symbols: `nvkm_object_search()` resolves a client handle under `client->obj_lock`; `nvkm_object_insert()/remove()` manage the client RB-tree; `nvkm_object_mthd()/ntfy()/map()/unmap()/bind()` are thin vtable dispatchers; `nvkm_object_init()` and `nvkm_object_fini()` recursively walk `object->tree`; `nvkm_object_del()` performs dtor, RB removal, list removal, and free.
- Dependencies/integration: depends on `nvkm_client`, `nvkm_engine`, object vtables (`struct nvkm_object_func`), Linux RB tree and list APIs, and debug/error logging helpers. This is the common base for user-visible and internal object classes.
- Risks/study notes: suspend-time rollback is asymmetric and subtle: `nvkm_object_fini()` can restart failed objects/children only when suspend is requested. `nvkm_object_new_()` only supports `size == 0`; nonzero `size` returns `-ENOSYS`, so class constructors needing variable payloads must bypass it.
