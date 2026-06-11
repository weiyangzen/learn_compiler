# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/ltc.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/ltc.h`
L2/tiling cache subdevice definition. `struct nvkm_ltc` tracks LTC/LTS counts, tag RAM, compression-tag ranges, and ZBC color/depth/stencil tables, with helpers to allocate/retrieve ZBC entries and invalidate/flush cache. Integration role is compression/cache management for FB/MMU/GR. Risk is correctness of tag and ZBC programming across engines.
