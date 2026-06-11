# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/layout.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/layout.h`
Macro data file describing the canonical subdevice and engine layout. It enumerates all singleton and instanced components (`NVKM_SUBDEV_*`, `NVKM_ENGINE_*`) and is included multiple times under different macro definitions to generate enums, pointers, and constructor slots. Integration role is structural code generation; risk is very high coupling, because adding/removing entries changes `nvkm_device`, `nvkm_subdev_type`, and chip descriptor layouts.
