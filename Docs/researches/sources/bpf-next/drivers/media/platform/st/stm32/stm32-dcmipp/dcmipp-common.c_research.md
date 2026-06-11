# Research: sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-common.c

Source group: `group-002216-76e4cbfd1847`
Grouped report: `Docs/researches/groups/group-002216-76e4cbfd1847_research.md`

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-common.c`
- Purpose: shared helper implementation for DCMIPP entity/pad allocation and subdev registration.
- Important symbols: `dcmipp_pads_init()` allocates and initializes media pads; `dcmipp_ent_sd_register()` sets up a `v4l2_subdev`, media entity, pads, internal ops, and optional IRQ callbacks; `dcmipp_ent_sd_unregister()` tears subdevs down.
- Dependencies: media entity framework, V4L2 subdev registration, DCMIPP common header types.
- Integration role: removes repeated boilerplate across DCMIPP input/byteproc subdevs.
- Risks: cleanup sequencing matters because pad memory ownership is split between helpers and subdev release paths. `dcmipp_ent_sd_unregister()` cleans media entity before unregistering the subdev, so callers must not touch pad/entity state afterward.
- Study notes: this file is small but central; it explains why DCMIPP internal nodes all embed `struct dcmipp_ent_device`.
