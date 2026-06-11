# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/rm.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/rm.h`
- Purpose: shared RM subsystem interface definitions spanning generic and generation-specific implementations.
- Important symbols/config: `nvkm_rm_impl`, `nvkm_rm`, `nvkm_rm_wpr`, and the large `nvkm_rm_api` vtable hierarchy for GSP/RPC/CTRL/ALLOC/client/device/fbsr/disp/fifo/engines/GR.
- Dependencies: `subdev/gsp.h`, `handles.h`, many forward declarations, and external r535/r570 symbols.
- Integration role: the abstraction boundary that lets core GSP code call family-specific RM helpers while reusing common infrastructure.
- Risks: the nested vtable structure is large and sparsely populated per generation; missing function pointers are a realistic integration hazard. ABI-sensitive typedef forward declarations (`DOD_METHOD_DATA`, etc.) must match extracted headers.
- Study notes: visible externs show r570 is an incremental fork over r535, not a fully separate implementation.
