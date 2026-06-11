# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bar.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bar.h`
BAR subdevice definition. `struct nvkm_bar` tracks BAR2 support, flush helpers, and caching preference; exported functions return BAR1/BAR2 VMMs, reset/init/fini BAR mappings, and flush write-combining state. Integration role is CPU-visible aperture management bridging MMU and host mappings. Risk is cacheability/flush correctness.
