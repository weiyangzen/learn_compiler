# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_enum.h

Source group: `group-001546-1f8d93fef280`
Grouped report: `Docs/researches/groups/group-001546-1f8d93fef280_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_enum.h`
- Purpose: numeric protocol/type vocabulary paired with the SMU register map. It defines message IDs, version constants, ROM markers, memory/surface layout enums, debug block IDs, format encodings, cache/memory policy enums, and power-control state values.
- Important symbols/configuration: `SMC_MSG_*` values define firmware mailbox commands; `SMC_VERSION_MAJOR/MINOR`, `SMC_HEADER_SIZE`, and `ROM_SIGNATURE` describe firmware/ROM metadata; tiling/layout enums like `ArrayMode`, `PipeConfig`, `NumBanks`, `TileSplit`, `MicroTileMode`, and `SurfaceArray` encode address-library and surface-layout choices; format enums like `SurfaceFormat`, `ColorFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT` encode hardware-visible pixel/buffer formats; `DebugBlockId` and its `OLD/BY2/BY4/BY8/BY16` variants map debug/perf routing targets; `MEM_PWR_*` enums encode memory power state control.
- Dependencies: consumers of this header must write these exact enum values into register bitfields, firmware messages, or buffer/surface descriptors. It complements the register-address header but does not define the bitfield layouts itself.
- Integration role: this file bridges driver policy to hardware encoding. It is likely used by SMU command code, graphics/memory tiling setup, texture/render-target configuration, debug/perf tooling, and low-power state programming.
- Risks: these enums are ABI-sensitive despite looking like C types. Renumbering, reordering, or confusing similarly named families (`ColorFormat` vs `SurfaceFormat`, `BUF_*` vs `IMG_*`, `DebugBlockId` vs legacy/compressed variants) would silently program wrong hardware values. Reserved gaps also imply that not all integer values are valid.
- Study notes: the file mixes several conceptual domains in one place, so study it by cluster rather than top-to-bottom. Start with `SMC_MSG_*` for firmware interaction, then surface/format enums for graphics programming, then debug-block enums for tooling/perf paths, and finally memory-power enums for SMU power-state control.
