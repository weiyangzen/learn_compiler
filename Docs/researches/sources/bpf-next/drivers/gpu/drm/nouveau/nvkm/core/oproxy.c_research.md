# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/oproxy.c

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/oproxy.c`
- Purpose: proxy object wrapper that exposes another `nvkm_object` through an alternate lifecycle and optional pre/post hooks.
- Important symbols: forwarding handlers `nvkm_oproxy_mthd()/ntfy()/map()/unmap()/bind()/sclass()/uevent()` delegate to `oproxy->object`; `nvkm_oproxy_init()/fini()/dtor()` sandwich inner object operations with `oproxy->func->{init,fini,dtor}[0/1]`; `nvkm_oproxy_func` is the proxy vtable.
- Dependencies/integration: built on top of `nvkm_object`; requires `struct nvkm_oproxy` and `struct nvkm_oproxy_func` from `core/oproxy.h`. Likely used when a class wants to interpose policy or setup/teardown around an existing object implementation.
- Risks/study notes: proxy init/fini directly call the wrapped object’s `func->init/fini` rather than `nvkm_object_init/fini`, so child-tree recursion is not added here. `unmap()` tolerates a missing wrapped object, implying the dtor path can null it before higher layers stop touching the proxy.
