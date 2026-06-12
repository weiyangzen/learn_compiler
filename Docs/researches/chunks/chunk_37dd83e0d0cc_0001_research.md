# Chunk Research: chunk_37dd83e0d0cc_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`
Line range: 1-2468

## Scope

This chunk is the opening portion of a generated AMD GC 10.3.0 register offset header. It contains the license, the beginning of the include guard `_gc_10_3_0_OFFSET_HEADER`, three SQ debug offset macros before the first address-block annotation, then register-offset macro pairs for several GC register blocks. The chunk stops in the middle of the `gc_padec` block at `mmPA_SC_BINNER_EVENT_CNTL_3`; the rest of PADEC and the include guard close are outside this chunk.

Within lines 1-2468 there are 2426 `#define` directives: 1213 register offset macros, 1212 `_BASE_IDX` companion macros, and the include-guard macro. Every complete register entry in this range has a paired base-index macro with value `0`; `mmPA_SC_BINNER_EVENT_CNTL_3` is split from its companion by the chunk boundary.

## APIs And Exposed Symbols

The "API" of this chunk is preprocessor symbols consumed by AMDGPU and related GC/IP helper macros. No functions, structs, enums, or executable statements are declared here.

Primary symbol families exposed here:

- `mmSQ_DEBUG_STS_GLOBAL`, `mmSQ_DEBUG_STS_GLOBAL2`, and `mmSQ_DEBUG` at lines 25-30. These appear before an address-block comment and map to offsets `0x10A9`, `0x10B0`, and `0x10B1`.
- `mmSDMA0_*` from the `gc_sdma0_sdma0dec` block, lines 32-1071. This covers SDMA0 global/control/status registers, GFX queue registers, PAGE queue registers, and RLC0 through RLC7 queue register windows.
- `mmSDMA1_*` from the `gc_sdma1_sdma1dec` block, lines 1074-2113. This mirrors the SDMA0 structure with offsets shifted by `0x0600`.
- `mmGRBM_*` and `mmVIOLATION_DATA_ASYNC_VF_PROG` from `gc_grbmdec`, lines 2116-2199. These expose global graphics register-bus manager control/status, soft reset, trap, scratch, fence, and violation data offsets.
- `mmCP_*` and two `mmCONFIG_RESERVED_REG*` entries from `gc_cpdec`, lines 2202-2355. These cover command processor CPC/CPF/ME/MEC/PFP/CE status, busy/stall counters, instruction pointers, ring read pointers, queue thresholds, queue availability, command index/data, and privileged violation address offsets.
- `mmVGT_*`, `mmWD_*`, `mmGE_*`, `mmCC_GC_*`, `mmGC_USER_*`, `mmIA_*`, and `mmPA_*` from the beginning of `gc_padec`, lines 2358-2468. These cover primitive assembly, vertex geometry/tessellation ring sizing, WD/IA UTCL1, shader-array config, DMA primitive/control, and early PA/SC binning/event controls.

Consumers are expected to use these symbols with AMDGPU register access helpers such as `SOC15_REG_ENTRY*`, `RREG32_SOC15_IP`, `WREG32_SOC15_IP`, and SDMA-specific offset helpers. Repository references show this exact header included by `amdgpu/sdma_v5_2.c`, `amdgpu/gfxhub_v2_1.c`, `amdgpu/amdgpu_amdkfd_gfx_v10_3.c`, and `pm/swsmu/smu11/vangogh_ppt.c`.

## Control Flow

There is no runtime control flow in this chunk. Preprocessor control flow begins with:

- License comment, lines 1-20.
- Include guard open, lines 22-23.

All remaining content is declarative macro data. The guard is not closed in this chunk because the file continues beyond line 2468.

The implicit driver control flow comes from downstream register-access code: callers choose a symbol, optionally combine it with an IP instance or SDMA instance offset, then perform MMIO reads/writes through AMDGPU helpers. For SDMA queues, the repeated register layout allows code to select a queue window by symbolic base register plus engine/queue-specific offset arithmetic.

## State Model

This header itself owns no mutable state. It encodes hardware register address state as compile-time constants:

- Register offset values are 16-bit-looking hexadecimal constants relative to the GC IP register namespace used by the SOC15 register access layer.
- `_BASE_IDX` values are all `0` in this chunk, indicating the base-address table index used by SOC15-style register addressing for these symbols.
- SDMA0 and SDMA1 contain matching logical register sets. SDMA1 offsets are consistently `0x0600` higher than the corresponding SDMA0 offsets in this range, matching the `gc_sdma1_sdma1dec` block base shift.
- Queue register windows repeat across `GFX`, `PAGE`, and `RLC0` through `RLC7`, with each window exposing ring buffer control/base/read/write pointer, polling address, indirect buffer, skip/context/doorbell/status, watermark, CSA, preempt, AQL, minor pointer update, and mid-command data/control registers.

## Dependencies

Direct textual dependencies inside this chunk are minimal:

- It depends on C preprocessing and include-guard semantics only.
- It has no `#include` directives.
- Register field masks, shifts, and reset defaults are not in this offset header. They are expected from adjacent generated headers such as `gc_10_3_0_sh_mask.h` and `gc_10_3_0_default.h`.
- Correct interpretation depends on AMD GC 10.3.0 hardware register maps and the AMDGPU SOC15 GC IP addressing layer.

Observed downstream dependencies in the repository include:

- `amdgpu/sdma_v5_2.c` includes this header and uses `mmSDMA0_GFX_RB_CNTL` through `sdma_v5_2_get_reg_offset(...)` for SDMA ring setup and updates.
- `amdgpu/gfx_v10_0.c` references `mmCP_CPC_STATUS` in register-name tables.
- `amdgpu/gfxhub_v2_1.c` includes this GC 10.3.0 offset header for graphics hub programming.
- `pm/swsmu/smu11/vangogh_ppt.c` includes this header for Van Gogh SMU/GFX register interaction.

## Risks And Sharp Edges

- The chunk is generated register data. Manual edits risk desynchronizing offsets from the hardware specification and from paired `_sh_mask`/`_default` headers.
- The file-level include guard is opened here but not closed in this chunk. Tools analyzing only this range must not infer a malformed header from the missing `#endif`.
- The PADEC block is cut off at line 2468. Any summary of `gc_padec` from this chunk is incomplete.
- `mmCP_RB0_RPTR` and `mmCP_RB_RPTR` both map to `0x0f60` in lines 2296-2299. This appears intentional aliasing, but consumers must avoid treating unique macro names as proof of unique hardware offsets.
- SDMA0 and SDMA1 are almost mirror images with a fixed offset delta. A generation or copy error in either side would be easy to miss visually because of the high repetition.
- Symbol names are globally preprocessor-visible after inclusion. Including multiple ASIC offset headers with overlapping `mm*` names in the same translation unit can create macro redefinition hazards unless the existing AMDGPU include structure isolates them.
- `_BASE_IDX` is uniformly `0` here. If future ASIC variants use nonzero base indices, code that assumes `0` from this header pattern may fail when moved across generated headers.

## Unresolved Cross-Chunk References

- The remainder of `gc_padec` begins immediately after this chunk with `mmPA_SC_BINNER_EVENT_CNTL_3_BASE_IDX` and additional PA/SC registers, followed by later address blocks such as `gc_sqdec`. A complete PADEC map requires the next chunk.
- The include guard close and any trailing definitions are outside this range.
- Bit-level meanings for all registers are outside this offset header and must be resolved through the corresponding shift/mask header and AMDGPU call sites.
- Runtime semantics for writes to SDMA, GRBM, CP, VGT, GE, WD, IA, and PA registers are not visible here; they must be inferred from driver users and hardware documentation.
- The three `mmSQ_DEBUG*` entries at lines 25-30 are in the file before the first address-block annotation, while the main SQ block appears later outside this chunk. Their address-block ownership should be confirmed against later chunks or the generator source.
