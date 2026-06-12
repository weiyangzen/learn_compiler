# Chunk Research: chunk_66b062c611ae_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/soc24_enum.h`

Line range: 14963-20493

## Scope

This chunk is a mid-file slice of the generated-style AMD `soc24_enum.h` hardware enumeration header. It exports C `typedef enum` names and `#define` constants used as numeric selectors for GPU register fields, performance counters, texture/filter modes, cache operations, shader processor state, and depth/stencil behavior. There is no executable logic in this range; the main API surface is the set of symbolic constants and their fixed integer encodings.

The chunk starts inside the tail of `PH_PERFCNT_SEL` and ends inside `SU_PERFCNT_SEL`, so both enum definitions are cross-chunk partials.

## APIs and Constants

Visible enum exports include:

- `PH_PERFCNT_SEL` tail entries for primitive/header path performance selectors. The visible part covers `SC3` through `SC7` PA FIFO events, per-SC arbitration/stall/starve/busy/send/credit events, aggregate `PH_PERF_SEL_1..8_SC_ARB_*` selectors, and `PH_PERF_SC0..SC7_FIFO_STATUS_0..3`. The enum closes at line 15553, but its declaration starts before this chunk.
- `PhSPIstatusMode`, selecting largest PA/PH FIFO count, arbiter-selected PA/PH FIFO count, or disabled SPI status mode.
- SC/raster/binning control enums: `BinEventCntl`, `BinMapMode`, `BinSizeExtend`, `BinningMode`, `PkrMap`, `PkrXsel`, `PkrXsel2`, `PkrYsel`, `RbMap`, `RbXsel`, `RbXsel2`, `RbYsel`, `ScMap`, `ScUncertaintyRegionMode`, `ScUncertaintyRegionMult`, `ScXsel`, `ScYsel`, `SeMap`, `SePairMap`, `SePairXsel`, `SePairYsel`, `SeXsel`, and `SeYsel`.
- `SC_PERFCNT_SEL`, a large screen/rasterizer performance selector enum. It spans window-valid/busy counters, stalls/starves by PA/DB/SPI/BCI, primitive/tile/supertile histograms, QZ/P0 HiZ/detail/early-Z counters, PA/SPI/SC FIFO and event signals, PBB batch/bin metrics, PK/VRS counters, backend stalls, VRC/GL1X/VRS/PWS events, and PKR/PC/SPI wave-send metrics.
- VRS enums: `VRSCombinerModeSC` and `VRSrate`.
- TC enums: `TC_EA_CID`, `TC_NACKS`, `TC_OP`, and `TC_OP_MASKS`. `TC_OP` defines read/write, atomic with-return and no-return variants, cache invalidation/writeback operations, NOP return/ack selectors, metadata invalidation, and 32-bit/64-bit operation groups. `TC_OP_MASKS` provides bit masks for denorm flushing, 64-bit operation class, and no-return operation class.
- SPI/PC enums: `CLKGATE_BASE_MODE`, `CLKGATE_SM_MODE`, `CovToShaderSel`, `PC_PERFCNT_SEL`, `SPI_FOG_MODE`, `SPI_LB_WAVES_SELECT`, `SPI_PERFCNT_SEL`, `SPI_PNT_SPRITE_OVERRIDE`, `SPI_PS_LDS_GROUP_SIZE`, `SPI_SAMPLE_CNTL`, `SPI_SHADER_EX_FORMAT`, and `SPI_SHADER_FORMAT`.
- SQ enums and constants: `SH_MEM_ADDRESS_MODE`, `SH_MEM_ALIGNMENT_MODE`, `SQG_PERF_SEL`, `SQ_CAC_POWER_SEL`, `SQ_EDC_INFO_SOURCE`, `SQ_IBUF_ST`, `SQ_IMG_FILTER_TYPE`, `SQ_IND_CMD_CMD`, `SQ_IND_CMD_MODE`, `SQ_INST_STR_ST`, `SQ_INST_TYPE`, `SQ_LLC_CTL`, `SQ_NO_INST_ISSUE`, `SQ_OOB_SELECT`, `SQ_PERF_SEL`, `SQ_ROUND_MODE`, `SQ_RSRC_BUF_TYPE`, `SQ_RSRC_FLAT_TYPE`, `SQ_RSRC_IMG_TYPE`, `SQ_SEL_XYZW01`, `SQ_TEX_*`, `SQ_WATCH_MODES`, `SQ_WAVE_FWD_PROG_INTERVAL`, `SQ_WAVE_SCHED_MODES`, and `SQ_WAVE_TYPE`.
- SQ `#define` exports for `SQ_WAVE_TYPE_PS0`, `SQ_FLAT`, `SQ_SCRATCH`, `SQ_GLOBAL`, `SQIND_*` partition offsets/sizes, decoder address ranges such as `SQ_GFXDEC_*`, `SQDEC_*`, `PFVF_SQDEC_*`, `SQPERFSDEC_*`, `SQPERFDDEC_*`, `SQGFXUDEC_*`, `SQPWRDEC_*`, dispatcher limits, max program SGPR/VGPR counts, exception-bit identifiers, hardware-inserted instruction IDs, waitcnt/dependency partition sizes, and SQ arbiter issued/stalled state IDs.
- GL1/GRBMH/TA/TEX/TCP/TD/GL2/SX/DB/SU-related enums: `GL1A_PERF_SEL`, `GL1C_PERF_SEL`, `GL1XA_PERF_SEL`, `GL1XC_PERF_SEL`, `GRBMH_PERF_SEL`, `TA_PERFCOUNT_SEL`, `TEX_*`, `TVX_TYPE`, `TA_TC_ADDR_MODES`, `TA_TC_REQ_MODES`, `TCP_*`, `TD_PERFCOUNT_SEL`, `GL2A_PERF_SEL`, `GL2C_PERF_SEL`, `SX_BLEND_OPT`, `SX_DOWNCONVERT_FORMAT`, `SX_OPT_COMB_FCN`, `SX_PERFCOUNTER_VALS`, depth/stencil enums, and the beginning of `SU_PERFCNT_SEL`.

## Control Flow

There is no runtime control flow, no macros with branches, and no inline functions in this line range. The file layout is declarative:

1. Section comments group constants by GPU block (`SC`, `TC`, `SPI`, `SQ`, `GL1`, `GRBMH`, `TA`, `TD`, and later depth/stencil/SU-related blocks).
2. Each `typedef enum` binds symbolic names to fixed hexadecimal integer values.
3. Several SQ value groups use `#define` rather than enums for address ranges, sizes, bit positions, exception identifiers, and state IDs.

Consumer control flow exists outside this file: driver code can write these numeric selectors into hardware registers, compare decoded register fields against enum values, or use them for performance counter programming. That code is not visible in this chunk.

## State and Data Model

State represented here is hardware-visible state, not mutable C state. Important data-model patterns visible in the chunk:

- Performance selector enums use sparse and dense numeric ranges that must match the SOC24 hardware ABI. Examples include dense `SC_PERFCNT_SEL` values from `0x0` upward with reserved holes, sparse `SPI_PERFCNT_SEL` stage groups, and large `DB_PERF_SEL_*` ranges inside `PerfCounter_Vals`.
- Many repeated selector families encode instance numbers in the symbol name, not in a nested type: `SC0..SC7`, `PA0..PA7`, `PS0..PS3`, `DB0..DB7`, `GL2C0..GL2C7`, `CLIENT0..CLIENT27`, and shader-engine-specific `SE0..SE3`.
- Reserved names are explicit enum members with fixed encodings. They preserve holes and binary compatibility even when a value has no public semantic meaning.
- The SQ `#define` groups model bitfield offsets/sizes, decoder ranges, maximum resource counts, and special instruction IDs. These are constants used for register decoding or encoding rather than enum domains.
- Several mode enums use small 2-bit or 3-bit domains for register fields, such as texture clamp/filter/depth-compare, stencil operation, Z mode, VRS rate/combiner, cache policies, and compression overrides.

## Dependencies

This chunk has no local `#include`s and no direct dependencies on C functions, types, or macros declared elsewhere in the visible range. Its dependencies are semantic and external:

- It depends on AMD SOC24 hardware register specifications for the exact numeric values and reserved holes.
- It is likely consumed by AMDGPU register programming, debugging, tracing, performance counter, and register decode code elsewhere in the Linux tree.
- The names imply relationships with GPU blocks: `PH`, `SC`, `PA`, `PBB`, `PKR`, `SPI`, `SQ`, `SQC`, `SP`, `GL1`, `GL2`, `TA`, `TC`, `TCP`, `TD`, `SX`, `DB`, and `SU`.
- `TC_OP_MASKS` depends on the bit layout of `TC_OP`; its mask values are meaningful only if the operation encoding remains compatible.
- Texture and shader-resource enums mirror fields in image/buffer/sampler descriptors; DB/SX/SC/VRS enums mirror graphics pipeline state and perf counter selectors.

## Risks

- Numeric ABI risk is high: changing any assigned value can break hardware programming, debug decode, or performance counter selection.
- Partial enum boundaries increase merge risk. This chunk starts with `PH_PERFCNT_SEL` entries whose typedef begins before line 14963, and ends before `SU_PERFCNT_SEL` closes.
- Sparse value ranges and reserved placeholders are intentional. Normalizing or compacting them would silently corrupt hardware encodings.
- Some symbols use similar names across SQ and TEX namespaces, such as `SQ_TEX_CLAMP` versus `TEX_CLAMP`, with different enum type names but related value meanings. Automated consumers must choose the correct namespace.
- `TC_OP_MASK_FLUSH_DENROM` appears to spell `DENROM`, not `DENORM`. If this mirrors generated upstream naming, changing it would break source compatibility; if consumers expect `DENORM`, the typo can cause lookup mistakes.
- `PerfCounter_Vals` is generic and DB-specific by content. The broad type name can collide conceptually with other performance-counter enums even though the C typedef itself is unique in this header.
- There are many line-local reserved names (`SC_PERF_SEL_RESERVED_*`, etc.). They should not be inferred as available programmable events without hardware documentation.

## Unresolved Cross-Chunk References

- `PH_PERFCNT_SEL` begins before line 14963. Earlier chunks are needed to understand its full selector range, enum declaration line, and earlier PH event families.
- `SU_PERFCNT_SEL` begins at line 20281 but does not close within this chunk. Later chunks are needed for the rest of SU performance selectors and the typedef terminator.
- The header guard, includes, licensing, generation metadata, and earlier/later block comments are outside this chunk.
- No consumers are visible here. Cross-file research is required to determine which selectors are actively used by AMDGPU runtime code, debugfs, perf tooling, or register dumps.
- The exact hardware register fields that accept these enum values are not in this chunk; they likely live in adjacent SOC24 register offset/mask headers or generated packet/register tables.
