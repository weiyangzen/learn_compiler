# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gpu.h

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gpu.h`
- Purpose: schema for per-GPU RM class metadata.
- Important symbols: `struct nvkm_rm_gpu` organizes display/usermode/fifo/CE/GR/NVDEC/NVENC/NVJPG/OFA class IDs and hooks; extern declarations cover all GPU-family descriptors in this subset.
- Dependencies/integration: central ABI consumed by GSP backends, engine creation, display creation, and FIFO setup.
- Risks/study notes: structural coupling is high; missing class fields break distant code.
