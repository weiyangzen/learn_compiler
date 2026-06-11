# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_enum.h

Source group: `group-001463-850862aae2f7`
Grouped report: `Docs/researches/groups/group-001463-850862aae2f7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_enum.h`

Purpose: register/ABI-facing enum catalog for AMD BIF 5.1-era GPU blocks. It defines the numeric encodings that other register headers, MMIO programming paths, packet builders, surface-addressing code, and perf/debug tooling must write into hardware fields. The file is pure data: no functions, macros beyond the include guard, or validation logic.

Important symbols/configuration:
- `DebugBlockId` plus `DebugBlockId_BY2/_BY4/_BY8/_BY16` enumerate debug/perf routing targets at full and compressed granularities. Names cover major GPU blocks (`VMC`, `GRBM`, `SQ`, `SDMA0`, `TCP*`, `TCC*`, `TA*`, `TD*`, `LDS*`) and include many `UNUSED`/`RESERVED` slots, which matters for preserving hardware numbering.
- Surface/layout enums define tiling and memory layout encodings: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `TileType`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `MacroTileAspect`.
- Address/config enums mirror GPU address-library style fields: `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, `NumLowerPipes`.
- Format enums encode color/depth/image/buffer formats and numeric interpretation: `DepthFormat`, `ZFormat`, `StencilFormat`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, `IMG_NUM_FORMAT`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorTransform`.
- Cache/power/perf control enums include `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, and memory power-control groups such as `MEM_PWR_FORCE_CTRL`.

Dependencies:
- Only standard C enum syntax and the local include guard `BIF_5_1_ENUM_H`.
- Semantic dependency is on matching hardware register field definitions elsewhere; this file supplies the legal literal values those fields expect.

Integration role:
- Serves as a shared source of truth for hardware-programming code in the AMD DRM driver stack.
- Likely paired with register-offset and bitfield headers so call sites can use symbolic names instead of raw constants when programming debug muxes, surface descriptors, cache policies, export formats, or memory-power states.
- Because values are explicit hex literals, these enums are ABI-like within the driver/hardware interface: renumbering would break register programming.

Risks:
- Many similarly named entries differ only by suffix/index (`TA0A` vs `TA10`, `TCP_RESERVED*`, `UNUSED*`), so manual use is error-prone.
- `RESERVED` and `UNUSED` values are intentionally present; code must not treat the enum sets as contiguous valid feature lists.
- Several domains overlap conceptually (`ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`) but are not interchangeable; mixing the wrong enum family would silently program incorrect bits.
- No type safety across register fields beyond C enum names, and C enums are effectively ints at compile time.

Study notes:
- Read this as a hardware encoding table, not an algorithmic header.
- Group the file mentally by subsystem: debug block routing, tiling/address config, pixel/depth/buffer formats, cache/perf, then power control.
- The `BY2/BY4/BY8/BY16` debug enums are reduced-resolution aliases for the same block space, useful when hardware fields expose coarser selection widths.
- The explicit value assignments are the key artifact; symbolic names are only helpful insofar as they preserve those exact encodings.
