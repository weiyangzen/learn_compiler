# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/client.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/client.h`
Kernel-internal client object definition. `struct nvkm_client` owns an object tree (`objroot`), client-visible debug level, UMEM list, and an event callback; `nvkm_client_new()` constructs it. Logging macros (`nvif_*`) tag messages with client name, handle, and class, so this header also defines a client-facing diagnostics contract. Concurrency around `obj_lock` and `lock` matters because object lookup and memory tracking are shared state.
