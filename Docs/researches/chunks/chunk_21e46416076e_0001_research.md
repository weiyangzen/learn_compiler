# Chunk Research: chunk_21e46416076e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_enum.h`
Line range: 1-4754

## Scope

This chunk covers the opening 4,754 lines of the generated AMD GFX 8.1 register documentation header. It begins with the license/header guard and then exposes hardware register field values as C `typedef enum` types and preprocessor `#define` constants. There are no functions, structs, runtime branches, or mutable storage in this range; the behavioral surface is the compile-time API of symbolic names mapped to fixed numeric register encodings.

The file continues beyond this chunk to line 6808. Most enum declarations in this chunk are complete, but `TCC_PERF_SEL` starts at line 4576 and continues past the chunk boundary, so the definition is not syntactically complete inside this range.

## APIs And Constants

The public API is a large set of globally visible enum tags, typedef names, enum constants, and macros. Important groups in this range:

- Lines 27-124 define color-buffer and surface-control enums: `SurfaceNumber`, `SurfaceSwap`, `CBMode`, `RoundMode`, `SourceFormat`, `BlendOp`, `CombFunc`, `BlendOpt`, `CmaskCode`, and `CmaskAddr`.
- Lines 125-543 define color-buffer performance and filter selectors: `CBPerfSel`, `CBPerfOpFilterSel`, and `CBPerfClearFilterSel`. `CBPerfSel` is large and maps CB pipeline, cache, DCC, fragment-count, blending, and RBP split events through `CB_PERF_SEL_RBP_INSERT_MISSING_LAST_QUAD = 0x194`.
- Lines 544-689 define command-processor identifiers and perfmon selector/state enums: `CP_RING_ID`, `CP_PIPE_ID`, `CP_ME_ID`, `SPM_PERFMON_STATE`, `CP_PERFMON_STATE`, `CP_PERFMON_ENABLE_MODE`, `CPG_PERFCOUNT_SEL`, `CPF_PERFCOUNT_SEL`, `CPC_PERFCOUNT_SEL`, and `CP_ALPHA_TAG_RAM_SEL`.
- Lines 690-714 define scalar CP/queue/register-space macros such as `SEM_*`, `IQ_*`, `VMID_SZ`, `CONFIG_SPACE*`, `UCONFIG_SPACE*`, `PERSISTENT_SPACE*`, and `CONTEXT_SPACE*`.
- Lines 715-1083 define DB/depth/stencil, occlusion, pixel-pipe, EDC, and GB tiling constants: `ForceControl`, `ZSamplePosition`, `ZOrder`, `ZpassControl`, `ZModeForce`, `ZLimitSumm`, `CompareFrag`, `StencilOp`, `ConservativeZExport`, `DbPSLControl`, `PerfCounter_Vals`, `RingCounterControl`, `PixelPipeCounterId`, `PixelPipeStride`, `GB_EDC_DED_MODE`, `GB_TILING_CONFIG_TABLE_SIZE`, and `GB_TILING_CONFIG_MACROTABLE_SIZE`.
- Lines 1084-1848 define GRBM, shader-engine, primitive/raster mapping, scan converter, and CSDATA selectors: `GRBM_PERF_SEL`, `GRBM_SE0_PERF_SEL` through `GRBM_SE3_PERF_SEL`, `SU_PERFCNT_SEL`, `SC_PERFCNT_SEL`, raster config enums such as `SePairXsel`, `SeMap`, `ScMap`, `PkrMap`, `RbMap`, and `CSDATA_*` constants.
- Lines 1849-2727 define SPI and SQ enums: `SPI_SAMPLE_CNTL`, `SPI_FOG_MODE`, `SPI_PNT_SPRITE_OVERRIDE`, `SPI_PERFCNT_SEL`, shader export formats, clock-gate modes, texture clamp/filter/resource enums, SQ selector/wave/thread-trace enums, `SQ_PERF_SEL`, SQ indirect command enums, EDC info source, rounding, interrupt encoding, export RAT instruction encodings, instruction-buffer states, and shader memory modes.
- Lines 2728-4147 are a macro-heavy SQ instruction/register encoding table. It includes SQ indirect register ranges, decoder ranges, maximum SGPR/VGPR counts, exception IDs, instruction encoding masks/fields (`SQ_ENC_*`), waitcnt/sendmsg/hwreg bitfield sizes and shifts, scalar/vector/DS/buffer/image/flat opcode values, source register aliases, DPP controls, hardware register IDs, and system message opcodes.
- Lines 4148-4575 define SX, texture/vertex/TVX, and TC operation enums: `SX_BLEND_OPT`, `SX_OPT_COMB_FCN`, `SX_DOWNCONVERT_FORMAT`, `TEX_*`, `VTX_*`, `TVX_*`, `TC_OP_MASKS`, `TC_OP`, credit enums, and `TC_NACKS`.
- Lines 4576-4754 are the first part of `TCC_PERF_SEL`, covering values from `TCC_PERF_SEL_NONE = 0x0` through `TCC_PERF_SEL_CLIENT69_REQ = 0xc5` inside this chunk.

## Control Flow

There is no runtime control flow. Inclusion flow is controlled only by the header guard:

- `#ifndef GFX_8_1_ENUM_H` / `#define GFX_8_1_ENUM_H` starts at lines 24-25.
- The matching `#endif` is outside this chunk because the full file extends beyond line 4754.

All declarations are processed linearly by the C preprocessor/compiler when the header is included. Enum values and macros are compile-time constants, so downstream control flow exists only in consumers that compare, switch on, or write these constants into hardware register fields.

## State And Data Model

This chunk defines no mutable runtime state. Its state model is a static mapping from symbolic names to hardware-specified numeric encodings.

The numeric values are hardware ABI. They encode register bitfield values, performance counter selectors, shader instruction opcodes, cache operation selectors, texture/resource format values, and address-space ranges. Many groups use contiguous value runs, but some intentionally contain holes, reserved names, repeated short names in different conceptual groups, or alias-like patterns. Consumers must treat the numeric values as authoritative rather than recomputing them from enum order.

## Dependencies

This chunk has no local `#include` directives and does not reference external C types. It depends only on the C preprocessor and compiler support for enums and integer constants.

The constants are coupled to AMD GFX 8.1 hardware register documentation and sibling generated register headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/`. A search in the local AMD source tree did not find a direct `#include` of this exact `gfx_8_1_enum.h`, so dependency edges may be via generated bundles, external build configurations, or unused/generated documentation artifacts in this subset.

Related cross-generation enum headers exist in the tree, including `gfx_8_0_enum.h` and larger SoC enum bundles. Names such as `CB_PERF_SEL_*` also appear in other generated enum headers with generation-specific numeric values, so include ordering and target ASIC selection matter.

## Risks

- Numeric-value drift is the primary risk. Any edit to a constant can silently program the wrong register field or select the wrong performance counter.
- Global namespace pollution is high. Enum constants and macros are unscoped C identifiers, and broad names such as `SQ_F`, `SQ_LT`, `SQ_EQ`, `SQ_GT`, `SQ_GE`, `SQ_SRC_*`, and `CB_PERF_SEL_*` can collide with other generated headers if included together.
- The chunk boundary bisects `TCC_PERF_SEL`. Any per-chunk parser that expects complete declarations will see an unterminated enum at line 4754.
- Several macro groups use repeated names with changed semantics nearby. For example, comparison-condition macros define `SQ_F`, `SQ_LT`, `SQ_EQ`, and related names more than once in the chunk. Because they are macros with the same values in the observed duplicates, this may compile without behavior change, but it is still a redefinition-sensitive area.
- Some names preserve generated/documentation spelling, including apparent typos such as `TC_OP_MASK_FLUSH_DENROM` and `DB_PEFF_SEL_prezl_tile_mem_stall`. Renaming would break consumers that rely on the generated identifiers.
- The full header guard closes outside this chunk. Isolated compilation of only lines 1-4754 would fail because both the guard and `TCC_PERF_SEL` remain open.

## Unresolved Cross-Chunk References

- `TCC_PERF_SEL` is incomplete in this chunk. The continuation after line 4754 must supply the remaining `TCC_PERF_SEL_CLIENT*` constants and closing `} TCC_PERF_SEL;`.
- The header guard closes after this chunk; the final `#endif` must be covered by a later chunk.
- Later chunks likely define additional texture, VGT, debug-block, surface format, tiling, memory type, and perfmon enums listed after `TCC_PERF_SEL` in the full-file enum map. Those later declarations are not summarized here except where they are needed to explain the incomplete boundary.
- Consumer behavior is unresolved in this chunk because no direct include users were found in the local AMD tree. Downstream chunks or merged research should determine whether this header is included indirectly, generated for documentation parity, or consumed outside the checked subset.
