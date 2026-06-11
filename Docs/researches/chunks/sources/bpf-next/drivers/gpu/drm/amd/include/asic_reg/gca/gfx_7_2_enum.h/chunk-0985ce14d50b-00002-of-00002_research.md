## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_enum.h`

This chunk is a hardware enum definition section for AMD GFX 7.2 register programming. It contains no executable logic, only numeric `typedef enum` constants plus `#define GSTHREADID_SIZE 0x2`, and ends the header guard with `#endif /* GFX_7_2_ENUM_H */`.

Important visible symbol groups:

- `VGT_*`: vertex geometry/tessellation enums for event types, DMA swap/index/buffer modes, output path, primitive grouping/order/conversion, GS mode/cut/output primitive, cache invalidation, tessellation type/partition/topology, stage enables, and `VGT_PERFCOUNT_SELECT`.
- `IA_PERFCOUNT_SELECT`, `WD_PERFCOUNT_SELECT`, `WD_IA_DRAW_TYPE`: input assembler / work distributor performance and draw metadata selectors.
- Surface/addressing enums: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, `NumLowerPipes`.
- Debug block mappings: `DebugBlockId`, legacy `DebugBlockId_OLD`, and compressed variants `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, `DebugBlockId_BY16`.
- Render/depth/color/format enums: `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, `IMG_NUM_FORMAT`.
- Tiling/cache/perf monitor enums: `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, `MacroTileAspect`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, `DepthArray`.

Dependencies are implicit rather than code-level: consumers must treat these numeric values as hardware ABI/register field encodings. The file does not include visible includes, structs, macros beyond one size define, or helper functions in this chunk.

Integration role: this header likely feeds AMDGPU register setup, command packet construction, perf counter selection, surface format description, tiling/address configuration, and debug block selection for GFX 7.2 ASICs. Its value is in stable symbolic names for literal register encodings.

Risks:

- Numeric values are hardware-contract values; changing names may be tolerable, changing values is not.
- Many identifiers are broad global C enum names, e.g. `POINTLIST`, `LINESTRIP`, `SurfaceFormat`, `ColorFormat`, which can collide if included in wider namespaces.
- Reserved entries are explicit and should not be reused casually.
- Multiple debug block ID tables coexist; consumers must choose the table matching the expected encoding width/layout.
- This is a partial chunk starting mid-enum, so the opening enum/header context is not visible here.

Study notes: read this as a reference table, not as logic. Group constants by the register field or packet field that consumes them, and verify against the corresponding GFX 7.2 register definitions before using a symbol. For debugging/perf work, distinguish VGT/IA/WD perf selector spaces; selector values are not interchangeable just because they share small integers.
