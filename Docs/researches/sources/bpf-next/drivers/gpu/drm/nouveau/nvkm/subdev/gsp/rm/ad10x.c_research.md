# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/ad10x.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/ad10x.c`
- Purpose: Ada RM GPU-class descriptor.
- Important symbols: `ad10x_gpu` publishes display classes, usermode class, GPFIFO class and doorbell hook, CE/GR/NVDEC/NVENC/OFA class IDs.
- Dependencies/integration: consumed by `ad102_gsp` RM binding and downstream engine/display constructors.
- Risks/study notes: data-only; incorrect class IDs would surface as allocation/control failures elsewhere.
