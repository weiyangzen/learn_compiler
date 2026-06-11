# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/device.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/device.h`
- Purpose: RM device/subdevice allocation ABI and class IDs.
- Important symbols: `NV01_DEVICE_0`, `NV0080_ALLOC_PARAMETERS`, `NV20_SUBDEVICE_0`, `NV2080_ALLOC_PARAMETERS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: backing structs for creating RM device/subdevice objects, including the internal handles seeded in `r535_gsp_get_static_info`.
- Risks: 64-bit VA fields and flags are ABI-visible; wrong alignment would corrupt later control calls on the object.
- Study notes: this is the base object hierarchy: client -> device -> subdevice.
