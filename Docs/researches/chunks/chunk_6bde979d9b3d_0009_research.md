# Chunk Research: chunk_6bde979d9b3d_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 19731-22335

## Scope

This chunk is a generated AMD GC 9.0 register field header segment. It exports C preprocessor macros of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`; it defines no functions, types, storage, or executable control flow. Consumers combine these symbols with register access helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15`, `RREG32_SOC15`, and direct bit operations to compose or decode 32-bit MMIO register values.

The visible register groups cover command processor draw/index and coherency fields, graphics frontend/scanner/shader tracing controls, GDS data and atomic access windows, performance counter data registers, performance counter selector registers, and the beginning of RLC streaming perfmon configuration.

## APIs And Exports

The public API in this chunk is entirely macro-based:

- Command processor and draw state: `CP_INDEX_BASE_ADDR`, `CP_INDEX_BASE_ADDR_HI`, `CP_INDEX_TYPE`, `CP_GDS_BKUP_ADDR`, `CP_GDS_BKUP_ADDR_HI`, `CP_SAMPLE_STATUS`, `CP_ME_COHER_CNTL`, `CP_ME_COHER_SIZE`, `CP_ME_COHER_SIZE_HI`, `CP_ME_COHER_BASE`, `CP_ME_COHER_BASE_HI`, and `CP_ME_COHER_STATUS`.
- Graphics selection and primitive/index state: `GRBM_GFX_INDEX`, `VGT_GSVS_RING_SIZE`, `VGT_PRIMITIVE_TYPE`, `VGT_INDEX_TYPE`, streamout filled-size registers, vertex index bounds, primitive restart, instance count, tessellation factor ring/memory fields, `VGT_HS_OFFCHIP_PARAM`, and `IA_MULTI_VGT_PARAM`.
- Geometry/draw buffer bases: `WD_POS_BUF_BASE(_HI)`, `WD_CNTL_SB_BUF_BASE(_HI)`, `WD_INDEX_BUF_BASE(_HI)`, and `VGT_INSTANCE_BASE_ID`.
- Screen/trap/stipple state: `PA_SU_LINE_STIPPLE_VALUE`, `PA_SC_LINE_STIPPLE_STATE`, `PA_SC_SCREEN_EXTENT_MIN/MAX_0/1`, and P3D/HP3D/general trap-screen enable, position, occurrence, and count fields.
- Shader thread tracing and cache control: `SQ_THREAD_TRACE_BASE`, `SQ_THREAD_TRACE_SIZE`, `SQ_THREAD_TRACE_MASK`, `SQ_THREAD_TRACE_TOKEN_MASK`, `SQ_THREAD_TRACE_PERF_MASK`, `SQ_THREAD_TRACE_CTRL`, `SQ_THREAD_TRACE_MODE`, `SQ_THREAD_TRACE_BASE2`, `SQ_THREAD_TRACE_TOKEN_MASK2`, `SQ_THREAD_TRACE_WPTR`, `SQ_THREAD_TRACE_STATUS`, `SQ_THREAD_TRACE_HIWATER`, `SQ_THREAD_TRACE_CNTR`, `SQ_THREAD_TRACE_USERDATA_0..3`, `SQC_CACHES`, and `SQC_WRITEBACK`.
- Texture/address and DB query counters: `TA_CS_BC_BASE_ADDR(_HI)`, `DB_OCCLUSION_COUNT0..3_LOW/HI`, and `DB_ZPASS_COUNT_LOW/HI`.
- GDS access and synchronization: `GDS_RD_*`, `GDS_WR_*`, `GDS_WRITE_COMPLETE`, `GDS_ATOM_*`, `GDS_GWS_RESOURCE_CNTL`, `GDS_GWS_RESOURCE`, `GDS_GWS_RESOURCE_CNT`, `GDS_OA_CNTL`, `GDS_OA_COUNTER`, `GDS_OA_ADDRESS`, `GDS_OA_INCDEC`, and `GDS_OA_RING_SIZE`.
- SPI configuration: `SPI_CONFIG_CNTL`, `SPI_CONFIG_CNTL_1`, and `SPI_CONFIG_CNTL_2`.
- Performance counter data outputs under `gc_perfddec`: `*_PERFCOUNTER*_LO/HI` for CPG, CPC, CPF, GRBM, GRBM SE0-SE3, WD, IA, VGT, PA_SU, PA_SC, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, RLC, and RMI. These are mostly full-width low/high counter fields.
- UTC/VM L2 perf outputs: `ATC_L2_PERFCOUNTER_LO/HI` and `MC_VM_L2_PERFCOUNTER_LO/HI`; the high halves also expose `COMPARE_VALUE`.
- Performance selector/control registers under `gc_perfsdec`: CPG/CPC/CPF selector fields, `CP_PERFMON_CNTL`, TC counter window selectors, latency selector fields, draw-object tracking fields, GRBM global and per-SE selector masks, and selector fields for WD, IA, VGT, PA_SU, PA_SC, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, and DB counters.
- RLC streaming perf monitor setup: `RLC_SPM_PERFMON_CNTL`, `RLC_SPM_PERFMON_RING_BASE_LO/HI`, `RLC_SPM_PERFMON_RING_SIZE`, and `RLC_SPM_PERFMON_SEGMENT_SIZE`.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is imposed by consumers:

- `REG_SET_FIELD(value, REG, FIELD, new_value)` clears `REG__FIELD_MASK` from `value`, shifts `new_value` left by `REG__FIELD__SHIFT`, masks it, and returns the combined register word.
- `REG_GET_FIELD(value, REG, FIELD)` masks and right-shifts a field from a sampled register word.
- Direct users may OR masks such as `GRBM_GFX_INDEX__SE_BROADCAST_WRITES_MASK` or shift values by `GRBM_GFX_INDEX__SE_INDEX__SHIFT`.

Because the register and field names are token-pasted by these helpers, every exported macro pair in this chunk is part of a compile-time ABI for AMDGPU, AMDKFD, and power-management code.

## State Modeled

The macros describe hardware state, not software-owned state:

- Address/state registers split 64-bit or larger concepts across low/high MMIO words. Several high address fields are intentionally narrower than 32 bits, commonly `0x000000FF`, `0x0000000F`, or `0x0000FFFF`.
- `GRBM_GFX_INDEX` selects or broadcasts writes across shader engines, shader arrays, and instances. This is stateful in hardware because later indexed register writes depend on the selected target.
- CP coherency fields model destination base enables and CP coherence base/size/status. Wrong field composition can affect cache flush/invalidate targeting.
- VGT/WD/IA/PA_SC fields model draw setup, primitive indexing, tessellation/offchip buffers, screen extents, trap screens, and line stipple state.
- `SQ_THREAD_TRACE_*` fields model trace buffer base, size, masks, mode, write pointer, status, and user data. These fields interact with profiling/debug flows and can gate interrupt generation or wrap behavior.
- `SQC_CACHES` and `SQC_WRITEBACK` expose shader-cache invalidate/writeback controls and completion/dirty status.
- GDS fields model manual read/write windows, burst transfers, atomic operands/results, global-wave-sync resource queues, ordered-append counters, and OA ring sizing.
- Performance counter data registers are readback state; selector/control registers determine what hardware events are counted, how counters are paired or multiplexed, which SIMD/SQC/client masks apply, and how SPM sampling is configured.
- `RLC_SPM_PERFMON_*` fields model the SPM ring base, size, segment layout, ring mode, and sample interval.

## Dependencies

This chunk depends on the surrounding generated register map set:

- Offset/default headers provide register addresses and default values; this header provides only field positions and masks.
- Consumers include this header through GC 9.0 paths in AMDGPU, AMDKFD, GMC/GFXHUB, SOC15 setup, virtualization, and Vega10 power-management code.
- The macro naming convention must match `REG_FIELD_SHIFT(reg, field)` and `REG_FIELD_MASK(reg, field)` helpers in AMDGPU headers, plus similar `CGS_REG_*` helpers.
- Event-selector values, enum meanings, and register address meanings are not defined here. For example, selector fields such as `PERF_SEL`, `CNTR_SEL*`, `PERF_MODE`, `CNTR_MODE`, and `SPM_MODE` require external register specifications or enum headers to interpret the numeric values.

## Risks

- Generated typo compatibility matters. Field names such as `CP_SAMPLE_STATUS__Z_PASS_ACITVE` appear misspelled but are exported tokens; correcting spelling without coordinated consumer changes would break builds.
- Mask/shift mismatches would silently program the wrong hardware bits through `REG_SET_FIELD` and `REG_GET_FIELD`. This is high-risk for broadcast selectors, cache/coherency controls, thread trace modes, GDS atomics, and perf-counter setup.
- Many fields are named `UNUSED` or `RESERVED` but still have masks. Consumers should avoid writing nonzero values unless the ASIC spec requires preservation, because reserved bits can change behavior across steppings.
- Several high address fields expose only partial address width. Consumers must split and mask GPU addresses according to the register definition rather than assuming a full 32-bit high word.
- Counter selector families are repetitive but not identical: some counters expose paired selector fields and modes, while later counters expose only `PERF_SEL`/`PERF_MODE` or only `PERF_SEL`. Bulk code that assumes uniform layouts can corrupt adjacent fields.
- `GRBM_GFX_INDEX` broadcast and index fields affect later register writes beyond the immediate write. Incorrect selection can target the wrong SE/SH/instance or accidentally broadcast.
- RLC SPM ring fields require coherent buffer allocation and correct sizing outside this header; this chunk only supplies bit packing, not lifetime or synchronization rules.

## Unresolved Cross-Chunk References

- The chunk starts at `CP_INDEX_BASE_ADDR`; immediately preceding CP EOP/completion/indirect-address macros are outside this chunk and are needed for a complete CP draw/indirect command register story.
- Register address macros such as `reg*`/`mm*` names live in companion offset headers and are not visible here.
- Default reset values live in companion default headers and are not visible here.
- Numeric meanings for performance events, thread-trace modes, primitive/index types, GDS atom op values, and CP coherency modes are not defined in this chunk.
- Line 22335 contains only the next block marker, `RLC_SPM_SE_MUXSEL_ADDR`; its actual field macros start after this chunk and must be researched in the following chunk.
