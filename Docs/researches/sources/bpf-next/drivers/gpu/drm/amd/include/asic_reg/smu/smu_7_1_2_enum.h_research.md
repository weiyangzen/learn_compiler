# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_enum.h

Source group: `group-001545-61e853392d1b`
Grouped report: `Docs/researches/groups/group-001545-61e853392d1b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_enum.h`

- Purpose: symbolic numeric definitions for SMU 7.1.2 firmware messages and many hardware-programmed enum fields, especially tiling/layout, format encoding, debug routing, perfmon, and memory-power controls.
- Important symbols/configuration:
  - Firmware/boot constants: `SMC_MSG_*` opcodes, `SMC_VERSION_MAJOR/MINOR`, `SMC_HEADER_SIZE`, `ROM_SIGNATURE`, and several SRAM/key-address range macros.
  - Memory/surface layout enums: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `RowTiling`, `PipeConfig`, `NumBanks`, `MacroTileAspect`, `MicroTileMode`, `TileSplit`, `SampleSplit`.
  - Format enums: `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, `IMG_NUM_FORMAT`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`.
  - Debug topology enums: very large `DebugBlockId` plus compatibility/packing variants `DebugBlockId_OLD`, `DebugBlockId_BY2`, `BY4`, `BY8`, `BY16`.
  - Misc control domains: `ColorTransform`, `CompareRef`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `MTYPE`, `MEM_PWR_*`.
- Dependencies: intended for low-level C code that writes numeric fields into registers or sends SMU messages. The file depends only on the C enum model and preprocessor; no structs/functions are defined.
- Integration role: this header translates raw hardware encodings into readable symbols. It is the semantic companion to register-address headers: register code uses values from here to fill field payloads correctly.
- Risks:
  - Many enums describe closely related but distinct encodings; mixing `SurfaceFormat`, `ColorFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT` would be easy and could silently misprogram hardware.
  - Multiple debug-block ID schemes coexist; using `OLD` or `BY*` values in the wrong context would misaddress tracing/debug hardware.
  - Numerous `RESERVED_*` entries indicate sparse or future hardware encodings; software should not assume these are safe values.
  - The file offers no compile-time domain separation beyond enum names; values are plain integers.
- Study notes: the best reading order is `SMC_MSG_*` first, then address/tiling enums, then format enums, then debug block maps, and finally perf/power-control enums. This file is mainly a hardware encoding dictionary, not policy or behavior.
