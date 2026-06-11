# Research: sources/bpf-next/drivers/media/platform/marvell/mcam-core.h

Source group: `group-002186-0a832528f715`
Grouped report: `Docs/researches/groups/group-002186-0a832528f715_research.md`

## `sources/bpf-next/drivers/media/platform/marvell/mcam-core.h`
- Purpose: shared public header for Marvell camera core types, register definitions, helper I/O accessors, and exported APIs.
- Important symbols: compile-time feature gates `MCAM_MODE_*`; `enum mcam_state`, `enum mcam_buffer_mode`, `enum mcam_chip_id`; main platform/core contract in `struct mcam_camera`; register accessor inlines `mcam_reg_*`; large hardware register/mask block for CCIC and MIPI support.
- Dependencies: vb2/v4l2/common kernel headers; buffer-mode macros depend on Kconfig-selected vb2 allocators.
- Integration role: ABI between platform frontends and `mcam-core.c`; frontends fill selected `mcam_camera` fields before calling `mccic_register()`.
- Risks/study notes: this header effectively defines the controller programming ABI. The buffer-mode support helper reflects build-time capabilities, so Kconfig choices directly change valid runtime modes.
