# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/fuc/os.h

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/fuc/os.h`
- Purpose: symbolic ABI header for PMU firmware “OS” messages, process names, MEMX opcodes, and I2C message bitfields.
- Important symbols: `PROC_*`, `KMSG_*`, `MEMX_*`, `I2C__MSG_*` field definitions.
- Dependencies: intended for both firmware-generation logic and host-side PMU protocol code.
- Integration role: documents the logical protocol embedded in the `.fuc*.h` firmware images.
- Risks: bitfield syntax like `24:31` is documentation-style, not C-evaluable macros; consumers must interpret these manually or via separate tooling.
