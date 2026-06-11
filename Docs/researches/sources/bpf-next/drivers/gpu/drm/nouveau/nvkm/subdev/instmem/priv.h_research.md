# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/priv.h

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/priv.h`
Purpose/role: private instmem interface defining backend ops and shared instobj helpers. Important symbols: `struct nvkm_instmem_func` (lifecycle, IO, memory allocation/wrapping, BAR0 window programming), `struct nvkm_instobj`, constructors/destructors, `r535_instmem_new()`. Dependencies: public `subdev/instmem.h`, `core/memory.h`. Risks/study notes: this is the ABI contract across `nv04`/`nv40`/`nv50`; backends selectively leave ops NULL, so callers must respect optionality.
