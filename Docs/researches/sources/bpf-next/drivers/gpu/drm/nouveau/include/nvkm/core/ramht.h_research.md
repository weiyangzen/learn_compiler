# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/ramht.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/ramht.h`
RAM hash table API used for handle-to-context lookups on older hardware paths. `struct nvkm_ramht` owns a GPU object and variable-length entry data; helpers create/destroy tables and insert/remove/search entries. It depends on `gpuobj.h` and `nvkm_object`; integration role is channel/object binding support. Risk is classic handle collision/bookkeeping correctness.
