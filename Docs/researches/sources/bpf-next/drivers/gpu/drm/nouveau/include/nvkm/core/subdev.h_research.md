# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/subdev.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/subdev.h`
Base class for all subdevices. `struct nvkm_subdev` carries device/type/instance identity, debug level, reference/enable state, interrupt hook, and backpointer slot; `nvkm_subdev_func` defines lifecycle and info/intr methods. Logging macros (`nvkm_*`) are also defined here and depend on both build-time and runtime debug thresholds. This header is structural infrastructure; risks are lock/use-count correctness and widespread macro coupling.
