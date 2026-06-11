# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_enum.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_enum.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_enum.h/chunk-916a84b8c64a-00001-of-00002_research.md` |
| 2 | 262144-376576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_enum.h/chunk-916a84b8c64a-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-916a84b8c64a-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_enum.h`

This chunk is the start of an AMD GFX 8.0 hardware-definition header. It exposes register-field enum values and raw numeric constants used by AMDGPU/DRM code to program GFX8 ASIC blocks, performance counters, texture/resource descriptors, shader pipeline state, and shader instruction encodings. The file is guarded by `GFX_8_0_ENUM_H` and has no visible `#include` dependencies.

Important symbols are mostly `typedef enum` groups and `#define` constants. Early enums cover color/depth pipeline state such as `SurfaceNumber`, `SurfaceSwap`, `CBMode`, `BlendOp`, `CompareFrag`, `StencilOp`, and `ZOrder`. Large perf-selector enums cover hardware counter programming: `CBPerfSel`, `CPG_PERFCOUNT_SEL`, `CPF_PERFCOUNT_SEL`, `CPC_PERFCOUNT_SEL`, `PerfCounter_Vals`, `GRBM_PERF_SEL`, `SU_PERFCNT_SEL`, `SC_PERFCNT_SEL`, `SPI_PERFCNT_SEL`, `SQ_PERF_SEL`, and `TCC_PERF_SEL`. Shader/resource enums cover sampler and image descriptors: `SQ_TEX_*`, `SQ_RSRC_*`, `TEX_*`, `VTX_*`, `TVX_*`, and `TC_OP`. The `SQ_*` macro blocks define GCN instruction encoding masks/opcodes/register numbers, including `SQ_ENC_*`, scalar/vector opcodes, DS/MUBUF/MTBUF/MIMG/FLAT operations, special SGPR/VGPR identifiers, thread-trace token formats, and wait-counter fields.

Configuration-like constants define register address-space ranges and fixed hardware widths/sizes, for example `CONFIG_SPACE_START/END`, `UCONFIG_SPACE_START/END`, `CONTEXT_SPACE_START/END`, `VMID_SZ`, `GB_TILING_CONFIG_TABLE_SIZE`, `SQ_MAX_PGM_SGPRS`, `SQ_MAX_PGM_VGPRS`, `SQ_THREAD_TRACE_TIME_UNIT`, and many `SQ_*_SHIFT` / `SQ_*_SIZE` bitfield constants. These are ABI/binary-tooling relevant because consumers must preserve exact numeric values when decoding command streams, shader ISA, perf counter selections, or register programming sequences.

Integration role: this header is a shared numeric vocabulary between generated ASIC register docs and C driver code. It likely gets included by GFX8 register headers or AMDGPU implementation files that construct register values, decode shader/debug state, or expose performance-monitoring events. There is no executable logic here; correctness depends entirely on value stability and matching the hardware documentation.

Risks and caveats: names are global and many are macros, so collisions are easy. Some macro names intentionally reuse short identifiers like `SQ_F`, `SQ_LT`, `SQ_EQ`, etc.; the chunk shows repeated definitions for some comparison aliases. Several visible spellings look typo-preserving, such as `CPF_PERF_SEL_CSF_BUSY_FOR_FECTHINC_STATE`, `DB_PEFF_SEL_prezl_tile_mem_stall`, and `TC_OP_MASK_FLUSH_DENROM`; consumers may depend on these exact names. The chunk ends mid-enum at `TCC_PERF_SEL_CLIENT120_REQ`, so later values, the enum terminator, and the final include guard close are not visible here.

Study notes: treat this as generated hardware ABI data, not hand-designed API. When changing or using it, verify bit widths in the target register field before casting enum values into masks. Prefer existing symbolic names over literals in driver code, but avoid “cleaning up” spellings or renumbering sparse opcode ranges unless all generated sources and hardware docs are updated together.

### Chunk 2: `chunk-916a84b8c64a-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_enum.h`

This chunk is a register-value enumeration header for AMD GFX 8.0 GPU blocks. It defines symbolic names for hardware bitfield values, event selectors, performance counter selectors, tiling modes, surface/image/buffer formats, cache policies, primitive topology settings, debug block IDs, and memory power-control modes. The file is purely declarative in this view: no functions, structs, or executable logic are present.

Important symbols include performance selector enums for texture/cache/frontend blocks: `TCA_PERF_SEL`, `TA_PERFCOUNT_SEL`, `TD_PERFCOUNT_SEL`, `TCP_PERFCOUNT_SELECT`, `VGT_PERFCOUNT_SELECT`, `IA_PERFCOUNT_SELECT`, and `WD_PERFCOUNT_SELECT`. These map counter/event names to exact numeric selector values used by hardware performance monitor registers.

Graphics pipeline configuration enums include `VGT_OUT_PRIM_TYPE`, `VGT_DI_PRIM_TYPE`, `VGT_DI_SOURCE_SELECT`, `VGT_DI_INDEX_SIZE`, `VGT_EVENT_TYPE`, `VGT_OUTPATH_SELECT`, tessellation stage enums such as `VGT_TESS_TYPE`, `VGT_TESS_PARTITION`, `VGT_TESS_TOPOLOGY`, and shader-stage enable enums such as `VGT_STAGES_LS_EN`, `VGT_STAGES_HS_EN`, `VGT_STAGES_ES_EN`, `VGT_STAGES_GS_EN`, and `VGT_STAGES_VS_EN`.

Memory, cache, and surface ABI-relevant enums include `TCP_CACHE_POLICIES`, `TCP_CACHE_STORE_POLICIES`, `TCC_CACHE_POLICIES`, `MTYPE`, `ArrayMode`, `PipeConfig`, `NumPipes`, `NumBanks`, `BankWidth`, `BankHeight`, `TileSplit`, `SampleSplit`, `SurfaceFormat`, `ColorFormat`, `DepthFormat`, `ZFormat`, `StencilFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`. These constants are likely consumed by register programming code and must match hardware packet/register encodings exactly.

Debug-related enums include `DebugBlockId`, `DebugBlockId_OLD`, and compacted block-id variants `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16`. The multiple variants indicate different debug addressing or aggregation schemes, but the chunk does not show consumers or selection logic.

Dependencies are minimal in the visible code. This header relies only on C enum syntax and a closing include guard, `#endif /* GFX_8_0_ENUM_H */`. There are no visible includes, macros except `GSTHREADID_SIZE`, or external type dependencies in this chunk.

Integration role: this file acts as a shared numeric contract between AMDGPU driver code and GFX 8.0 hardware registers/command packets. Call sites can use readable enum constants instead of hard-coded literals when programming performance counters, draw/primitive state, cache behavior, tiling, render/depth formats, debug muxes, and memory power controls.

Risks are mostly ABI/register-encoding risks. Renumbering, deleting, or “cleaning up” reserved values would be dangerous because reserved holes preserve hardware encodings. Similar-looking enums are not interchangeable: for example `SurfaceFormat`, `ColorFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT` overlap conceptually but encode different register fields. Debug block enums also have old and compacted variants with different numeric spaces.

Study notes: treat this as generated or hardware-derived source. When using it, start from the register field being programmed, then select the enum whose name matches that block/register domain. Preserve exact hex values, reserved entries, and naming quirks. The chunk is a partial view, beginning after an earlier enum and ending at the include guard, so file-level includes, guard opening, and earlier enum definitions are not visible here.
