# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gb20x.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gb20x.c`
- Purpose: RM GPU-class descriptor for GB20x.
- Important symbols: `gb20x_gpu` includes display classes, Blackwell usermode/fifo, CE with `grce_mask` hook, GR classes, NVDEC/NVENC/NVJPG/OFA classes.
- Dependencies/integration: used by `gb202_gsp`; `grce_mask` influences FIFO runlist decisions later.
- Risks/study notes: only this descriptor in the subset carries CE/GRCE topology policy.
