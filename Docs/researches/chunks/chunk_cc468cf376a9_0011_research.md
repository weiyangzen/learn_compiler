# Chunk Research: chunk_cc468cf376a9_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 24801-27320

## Scope

This chunk is a middle slice of the generated GC 10.1.0 shift/mask header for AMD GPU register bitfields. It contains preprocessor constants only: each visible register block is introduced by a `//REGISTER_NAME` comment and then defines `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.

The range starts in the tail of `VGT_GS_ONCHIP_CNTL` by providing the `GS_PRIMS_PER_SUBGRP` and `GS_INST_PRIMS_IN_SUBGRP` masks whose shifts are mostly above this chunk. It then covers large graphics-pipeline blocks for primitive assembly, streamout, rasterization, antialiasing, color buffer render targets, and command processor counters/semaphores. It ends at the complete `CP_WAIT_SEM_ADDR_HI` block; the next block, `CP_DMA_PFP_CONTROL`, begins immediately after this range.

The chunk has 2,145 visible `#define` lines and 373 register/comment markers. There are no functions, structs, enums, typedefs, inline helpers, or executable statements.

## APIs And Data Defined

- Public API surface is the macro namespace consumed by AMD register helpers: `REGISTER__FIELD__SHIFT` gives the low bit for a field, while `REGISTER__FIELD_MASK` gives its already-positioned 32-bit mask.
- Primitive/raster pipeline definitions include `PA_SC_MODE_CNTL_0`, `PA_SC_MODE_CNTL_1`, `PA_SC_LINE_CNTL`, `PA_SC_AA_CONFIG`, `PA_SU_VTX_CNTL`, guard-band clip/discard adjustment registers, conservative rasterization control, binning control, and NGG mode control.
- VGT/IA/WD definitions cover geometry and draw setup: `VGT_GS_PER_ES`, `VGT_ES_PER_GS`, `VGT_GS_OUT_PRIM_TYPE`, `VGT_DMA_SIZE`, `VGT_DMA_INDEX_TYPE`, primitive ID enable/reset, draw payload controls, `IA_MULTI_VGT_PARAM`, GS/ES ring item sizes, tessellation distribution, shader stage enables, LS/HS config, tessellation factor parameters, GS instance count, and streamout configuration.
- DB and alpha/depth-related definitions include `DB_HTILE_SURFACE`, `DB_SRESULTS_COMPARE_STATE0/1`, `DB_PRELOAD_CONTROL`, `DB_ALPHA_TO_MASK`, and polygon offset controls.
- Antialiasing sample-location definitions dominate the raster section. `PA_SC_AA_SAMPLE_LOCS_PIXEL_X0Y0_*`, `X1Y0_*`, `X0Y1_*`, and `X1Y1_*` pack sample coordinate nibbles for samples 0-15 across four pixel positions. `PA_SC_AA_MASK_X0Y0_X1Y0` and `PA_SC_AA_MASK_X0Y1_X1Y1` pack per-sample coverage masks.
- Color buffer definitions cover `CB_COLOR0` through `CB_COLOR7`. For each target, the chunk defines base, pitch, slice, view, info, attrib, DCC control, CMASK/FMASK base and slice, clear words, and DCC base field macros. Later repeated blocks define 8-bit base extension registers for color, CMASK, FMASK, and DCC bases, plus `ATTRIB2` and `ATTRIB3` metadata for all eight targets.
- Command processor and statistics definitions begin at `// addressBlock: gc_gfxudec`. This section defines EOP done address/data/fence fields, streamout addresses, 64-bit primitive and invocation counters, doorbell offsets, pipe/streamout cache-policy controls, scratch registers, append/atomic preop data, ME memory read/write addresses/data, and semaphore wait/signal address fields.
- Many full-register data fields intentionally use `0xFFFFFFFFL` masks with shift `0x0`, such as counts, scratch registers, clear words, append data, and low/high halves of 64-bit values.

## Control Flow

There is no runtime control flow in this chunk. It influences runtime behavior indirectly when C code includes this header and uses token-pasting/register-field macros to construct values for MMIO writes or decode MMIO reads.

The typical consuming flow is:

1. A GFX10/Navi source file includes `gc_10_1_0_offset.h` for register addresses and this header for field positions.
2. Code calls macros such as `REG_SET_FIELD(value, REGISTER, FIELD, field_value)` or `REG_GET_FIELD(value, REGISTER, FIELD)`.
3. Those helpers paste `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` from this file into mask/shift expressions.
4. The composed value is written to a register using the offset macro, or an existing register value is decoded into a field value.

Because this chunk covers draw, raster, color-buffer, streamout, CP stats, and semaphore/doorbell fields, bad constants here can redirect hardware state transitions without any C control-flow changes. For example, a wrong color-buffer DCC mask can alter compression programming, and a wrong CP semaphore address mask can corrupt wait/signal packet state.

## State And Data Effects

- The chunk itself is immutable compile-time data and has no side effects.
- Consuming state includes graphics pipeline mode bits, primitive assembly parameters, GS/tessellation/NGG setup, streamout buffer sizing and offsets, depth/HTILE policy, AA sample positions, conservative rasterization controls, color render-target layout/compression metadata, and command processor event/counter/semaphore state.
- Repeated `CB_COLORn_*` definitions represent eight render target slots. Consumers generally program these as arrays or per-slot sequences; all slots must preserve the same field layout with only the target index changing.
- Address-like fields encode alignment in the mask: doorbells use `DOORBELL_OFFSET` shifted by 2 with mask `0x0FFFFFFC`, append/ME memory addresses use low bits masked off, and semaphore addresses split swap bits from address bits.
- Several fields with names ending in `_HI` or `_LO` are halves of 64-bit counters or addresses. Correct pairing with neighboring offset definitions is required for coherent 64-bit values.
- The CP section marks some fields/registers obsolete, such as `CP_SC_PSINVOC_COUNT1_*` and `SCRATCH_UMSK`/`SCRATCH_ADDR`; those names remain part of the generated macro API and may be retained for ABI/source compatibility with common register tables.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`; it supplies `mm...` register address macros for the field macros in this chunk.
- This header is included by `amdgpu/gfx_v10_0.c`, `amdgpu/gfxhub_v2_0.c`, `amdgpu/sdma_v5_0.c`, `amdgpu/nv.c`, `amdgpu/mxgpu_nv.c`, `amdgpu/amdgpu_amdkfd_gfx_v10.c`, and KFD queue/MQD management files including `amdkfd/kfd_mqd_manager_v10.c`, `amdkfd/kfd_device_queue_manager_v10.c`, and `amdkfd/kfd_packet_manager_v9.c`.
- Field composition depends on AMD helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`; those helpers assume the exact `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` naming convention used here.
- Many visible register names correspond to state images in clear-state headers such as `amdgpu/clearstate_gfx10.h`, even when those headers store raw values rather than using this field header directly.
- ASIC-family neighbors such as `gc_10_3_0_sh_mask.h`, `gc_9_1_sh_mask.h`, and older `gca/gfx_*_sh_mask.h` contain related but not identical definitions. Cross-generation similarity is useful for orientation but is not a substitute for GC 10.1.0's generated contract.

## Risks And Invariants

- The primary invariant is exact hardware bitfield fidelity. Any change to a shift or mask can compile cleanly while programming a different field or losing high bits.
- Shift/mask pairs must stay consistent. For a contiguous field of width `n`, the mask should match `((1 << n) - 1) << shift`; single-bit masks should equal `1 << shift`. Review tools should verify this mechanically but account for full-width `0xFFFFFFFFL` masks.
- Macro names are API, not comments. Token-pasting consumers break if `REGISTER`, `FIELD`, `MASK`, or `__SHIFT` spelling changes.
- The chunk starts mid-register: `VGT_GS_ONCHIP_CNTL__ES_VERTS_PER_SUBGRP__SHIFT` and related shifts are above the requested line range. A chunk-local completeness check must not flag the first two mask lines as orphaned without consulting the previous chunk.
- The chunk ends cleanly after `CP_WAIT_SEM_ADDR_HI`, but the command processor block continues with `CP_DMA_PFP_CONTROL` after line 27320. Any per-file analysis of CP DMA or semaphore behavior needs the next chunk.
- Repeated color-target definitions are copy-pattern sensitive. A single target-specific typo in `CB_COLORn_INFO`, `ATTRIB`, `DCC_CONTROL`, base extension, or metadata fields would likely compile but only break one render target slot.
- Some generation differences are subtle. For example, neighboring GC versions rename or add high-bit fields in color-buffer info and raster mode registers. Porting constants between headers by visual similarity is risky.
- Address and doorbell masks encode alignment assumptions. Widening or narrowing them can produce invalid MMIO, semaphore, append, or fence addresses even if the raw register write succeeds.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the complete `VGT_GS_ONCHIP_CNTL` block and the preceding `VGT_GS_MODE` definitions visible just before line 24801.
- Next chunk context is needed for `CP_DMA_PFP_CONTROL` and the rest of the CP DMA/PFP command-processor field definitions following line 27320.
- Absolute register addresses and address-block base indexes are outside this chunk in `gc_10_1_0_offset.h` and generated SoC base-address data.
- Runtime semantics for values placed in fields such as `EVENT_TYPE`, `OUTPRIM_TYPE`, `FORMAT`, `NUMBER_TYPE`, `TILE_MODE_INDEX`, `CACHE_POLICY`, `SEM_SELECT`, and `COMMAND` depend on external enum/value tables or packet/register documentation not present in this header slice.
- The generator or source register database that produced this header is not visible here, so the authoritative reason for obsolete fields, reserved gaps, and repeated target layouts remains external.
