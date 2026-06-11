# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_enum.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_enum.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_enum.h/chunk-7b47a6da27d0-00001-of-00002_research.md` |
| 2 | 262144-373541 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_enum.h/chunk-7b47a6da27d0-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7b47a6da27d0-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_enum.h`

**Purpose:** Hardware documentation header for AMD GFX 8.1 GPU register/field values. The visible chunk is almost entirely `typedef enum` blocks and `#define` constants mapping symbolic names to exact numeric encodings used by the AMD DRM driver and related GPU register/packet/ISA tooling.

**Important symbols/configuration:** Defines render/backend enums such as `SurfaceNumber`, `SurfaceSwap`, `CBMode`, `BlendOp`, `CompareFrag`, `StencilOp`, texture/vertex formats, and raster routing fields. It also contains large performance counter selector enums for CB/DB/GRBM/SU/SC/SPI/SQ/TCC blocks, including `CBPerfSel`, `PerfCounter_Vals`, `SC_PERFCNT_SEL`, `SPI_PERFCNT_SEL`, `SQ_PERF_SEL`, and `TCC_PERF_SEL`. Command processor and perf control enums include `CP_RING_ID`, `CP_PIPE_ID`, `CP_ME_ID`, `CP_PERFMON_STATE`, and `CP_PERFMON_ENABLE_MODE`. Shader/ISA-related constants include SQ instruction encoding masks/bits (`SQ_ENC_*`), opcode numbers for scalar/vector/memory/image operations (`SQ_S_*`, `SQ_V_*`, `SQ_DS_*`, `SQ_BUFFER_*`, `SQ_IMAGE_*`, `SQ_FLAT_*`), register identifiers (`SQ_VCC_LO`, `SQ_EXEC_LO`, `SQ_TTMP*`, etc.), and thread trace token enums. Address-space/register windows are captured by constants like `CONFIG_SPACE_START/END`, `UCONFIG_SPACE_START/END`, `CONTEXT_SPACE_START/END`, `SQ_GFXDEC_BEGIN/END`, and perf decoder ranges.

**Dependencies:** This visible portion has no includes and no functions. It is a pure C header protected by `GFX_8_1_ENUM_H`. It depends on consumers treating these values as hardware ABI constants; the types are plain C enums/macros, not scoped C++ enums.

**Integration role:** The file is likely included by AMDGPU register headers and driver code that programs GFX 8.1 registers, decodes GPU state, configures performance counters, emits command packets, or interprets shader/SQ instruction fields. The numeric values are the integration contract with hardware, firmware, trace decoders, and any binary tooling that consumes AMD GPU encodings.

**Risks:** Values must not be renumbered or “cleaned up”; holes, reserved entries, and apparent typos may reflect generated hardware docs. The header heavily pollutes the preprocessor namespace with generic macros such as `SQ_F`, `SQ_LT`, `SQ_EQ`, and many `SQ_*` names. Some names are duplicated with identical values, while nearby semantic aliases differ by context, making accidental macro conflicts likely. Visible typo-like symbols include `DB_PEFF_SEL_prezl_tile_mem_stall`, `TC_OP_MASK_FLUSH_DENROM`, and `CPF_PERF_SEL_CSF_BUSY_FOR_FECTHINC_STATE`; correcting them could break consumers. Because this is chunk 1 of 2 and truncates mid-`TCC_PERF_SEL`, completeness cannot be verified from the prompt.

**Study notes:** Treat this as generated hardware ABI data rather than hand-written logic. For compiler or binary-tooling study, the most relevant visible sections are the SQ instruction encodings, opcode tables, register IDs, wait-count/sendmsg bitfield sizes/shifts, and thread-trace token definitions. For driver study, focus on register-space ranges, CP/GRBM/SPI/SQ/TC perf selector enums, texture/resource format enums, and raster config selectors.

### Chunk 2: `chunk-7b47a6da27d0-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_enum.h`

This chunk is the tail of a large AMD GFX 8.1 register/packet enum header. It contains hardware-facing numeric constants used to program or decode GPU blocks, especially texture/cache/performance counters, vertex geometry pipeline state, debug block IDs, surface tiling/layout formats, memory/cache policies, and perfmon modes. The file ends with `#endif /* GFX_8_1_ENUM_H */`, so this is a guarded C header fragment.

Important symbols are almost entirely `typedef enum` definitions with fixed hex values. Major groups visible here include:

- `TCC_PERF_SEL`, partially visible, ending with `TCC_PERF_SEL_CLIENT70_REQ` through `CLIENT127_REQ`.
- Texture/cache perf selectors: `TCA_PERF_SEL`, `TA_PERFCOUNT_SEL`, `TD_PERFCOUNT_SEL`, `TCP_PERFCOUNT_SELECT`.
- TCP policy/config enums: `TCP_CACHE_POLICIES`, `TCP_CACHE_STORE_POLICIES`, `TCP_WATCH_MODES`, `TCP_DSM_DATA_SEL`, `TCP_DSM_SINGLE_WRITE`.
- Geometry/input assembler/VGT enums: `VGT_OUT_PRIM_TYPE`, `VGT_DI_PRIM_TYPE`, `VGT_DI_SOURCE_SELECT`, `VGT_EVENT_TYPE`, `VGT_DMA_SWAP_MODE`, `VGT_INDEX_TYPE_MODE`, `VGT_OUTPATH_SELECT`, tessellation and shader-stage enums.
- Performance counter selectors: `VGT_PERFCOUNT_SELECT`, `IA_PERFCOUNT_SELECT`, `WD_PERFCOUNT_SELECT`.
- Debug address block mappings: `DebugBlockId`, plus coarser grouped variants `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, `DebugBlockId_BY16`.
- Surface/layout/format enums: `SurfaceEndian`, `ArrayMode`, tiling and bank configuration enums, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, numeric format enums, tile split/sample split/pipe config enums.
- Cache/memory/perf monitor controls: `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `MEM_PWR_*`.

Dependencies are minimal in this visible chunk: it declares constants only, with no includes, functions, structs, macros beyond `#define GSTHREADID_SIZE 0x2`, and no conditional compilation visible except the closing include guard. Consumers are expected to include this header and use these enum values directly when constructing register fields or decoding hardware state.

Its integration role is ABI/binary-tooling relevant: these values are not abstract application enums but exact hardware encodings. Changing names is source-compatible only if no users depend on them; changing numeric values would alter programmed GPU commands/register fields and can break driver behavior, perf tooling, trace decoding, or debugging. The `*_PERF_SEL` and `PERFMON_*` enums likely map directly to counter select fields, while format/tiling enums map to texture, buffer, render target, depth, and memory layout register fields.

Risks and study notes:

- The chunk starts mid-definition, so the earlier part of `TCC_PERF_SEL` is unavailable here.
- Many enums contain reserved values; those should be preserved exactly and not reused casually.
- Naming style is inconsistent by hardware block (`TA_PERF_SEL_*`, `vgt_perf_*`, `DBG_BLOCK_ID_*`), which likely mirrors generated register specs.
- Several related enums encode similar concepts with different prefixes, such as `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT`; they should not be assumed interchangeable despite overlapping values.
- Debug block grouping enums by 2/4/8/16 appear to compress or stride the full `DebugBlockId` map; use the variant matching the relevant register field width or addressing granularity.
- This header is best treated as generated or spec-derived data: edits should be mechanical, audited against the hardware register specification, and tested through compilation plus any driver/perf counter paths that consume the constants.
