# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_enum.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_enum.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_enum.h/chunk-0985ce14d50b-00001-of-00002_research.md` |
| 2 | 262144-343067 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_enum.h/chunk-0985ce14d50b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-0985ce14d50b-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_enum.h`

This chunk is the beginning of a generated-style AMD GFX 7.2 register enumeration header. It contains no functions or runtime logic; its purpose is to provide C enum names and `#define` constants for programming, decoding, and documenting GPU register fields, packet fields, shader instruction encodings, performance counter selectors, cache/texture formats, and primitive/event types.

Important symbol groups visible here include color/depth pipeline enums such as `SurfaceNumber`, `SurfaceSwap`, `CBMode`, `BlendOp`, `CompareFrag`, `StencilOp`, and `ConservativeZExport`; command processor/perf state enums such as `CP_RING_ID`, `CP_PIPE_ID`, `CP_ME_ID`, `CP_PERFMON_STATE`, `CPG_PERFCOUNT_SEL`, `CPF_PERFCOUNT_SEL`, and `CPC_PERFCOUNT_SEL`; graphics backend/performance selectors such as `CBPerfSel`, `PerfCounter_Vals`, `GRBM_PERF_SEL`, `SU_PERFCNT_SEL`, `SC_PERFCNT_SEL`, `SPI_PERFCNT_SEL`, `SQ_PERF_SEL`, `TA_PERFCOUNT_SEL`, `TD_PERFCOUNT_SEL`, `TCP_PERFCOUNT_SELECT`, `TCC_PERF_SEL`, `TCA_PERF_SEL`, and `TCS_PERF_SEL`; shader/texture/resource format enums such as `SQ_TEX_CLAMP`, `SQ_RSRC_IMG_TYPE`, `SQ_SHADER_FORMAT`, `SQ_SHADER_EX_FORMAT`, `TEX_*`, `TVX_*`; and instruction/opcode constants prefixed `SQ_`, covering GCN-style instruction encodings and opcodes including SOP, VOP, DS, MUBUF, MTBUF, MIMG, EXP, FLAT, buffer/image ops, compare ops, scalar/vector instructions, register identifiers, and special source operands.

Configuration-like constants define hardware address spaces and field widths, for example `CONFIG_SPACE_START/END`, `UCONFIG_SPACE_START/END`, `PERSISTENT_SPACE_START/END`, `CONTEXT_SPACE_START/END`, `VMID_SZ`, `GB_TILING_CONFIG_TABLE_SIZE`, `CSDATA_*_WIDTH`, SQ decoder ranges such as `SQ_GFXDEC_BEGIN/END`, register window sizes such as `SQIND_*_OFFSET/SIZE`, and instruction bit masks such as `SQ_ENC_*_BITS`, `SQ_ENC_*_MASK`, and `SQ_ENC_*_FIELD`. These constants are ABI/binary-tooling-relevant because consumers likely write exact bit patterns into GPU command streams or decode hardware traces/register values.

Dependencies are minimal in this chunk: it is guarded by `#ifndef GFX_7_2_ENUM_H` and uses only C `typedef enum` and preprocessor macros. There are no includes visible. Integration is by textual inclusion into AMD DRM GPU code or tooling that needs symbolic names for GFX 7.2 register fields, packet encodings, performance monitor programming, shader trace decoding, or hardware bring-up diagnostics.

Risks are mostly value-stability and namespace risks. The numeric values are hardware contracts; changing names, values, or ordering could silently misprogram registers or break decoders. Several macro names are reused with different meanings in the same header, such as `SQ_F`, `SQ_LT`, `SQ_EQ`, etc., which can be intentional aliasing but is dangerous for generic consumers. There are also spelling quirks that should not be “fixed” casually because external code may rely on them, e.g. `CPF_PERF_SEL_CSF_BUSY_FOR_FECTHINC_STATE`, `DB_PEFF_SEL_prezl_tile_mem_stall`, and `TC_OP_MASK_FLUSH_DENROM`. The chunk ends mid-definition in `VGT_EVENT_TYPE`, so this is only a partial view and the closing guard/content cannot be assessed here.

Study notes: treat this file as a hardware vocabulary map, not business logic. Useful reading strategy is to group prefixes by block: `CB` color buffer, `DB` depth buffer, `CP` command processor, `GRBM` graphics register bus manager, `PA/SC/SU/SPI/SQ` graphics frontend/shader blocks, `TA/TD/TCP/TCC/TCA/TCS` texture/cache blocks, and `VGT` vertex/geometry/tessellation events. For compiler or binary-tooling work, the `SQ_ENC_*`, `SQ_*` opcode, register, source operand, waitcnt, export, buffer/image/flat/DS, and thread-trace constants are the most directly relevant visible material.

### Chunk 2: `chunk-0985ce14d50b-00002-of-00002`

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
