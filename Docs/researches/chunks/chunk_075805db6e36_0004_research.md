# Chunk Research: chunk_075805db6e36_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h`
Line range: 14183-18444

## Scope

This chunk is the final slice of the GFX 7.2 generated register shift/mask header. It contains 4,260 visible `#define` lines and the closing `#endif /* GFX_7_2_SH_MASK_H */`; there are no functions, structs, enums, branches, loops, or executable statements.

The range starts in the middle of `TC_CFG_L1_LOAD_POLICY0`: `POLICY_0` is defined at lines 14181-14182 immediately before this chunk, while this chunk begins at `POLICY_1`. It then covers texture cache policy and watchpoint fields, clock-gating controls, GDS configuration/debug/performance fields, VGT/IA/WD draw and geometry/tessellation fields, large debug-register banks, performance-counter selectors and counters, and the final DIDT control/weight groups for SQ, DB, TD, and TCP.

The local API convention is:

- `REGISTER__FIELD_MASK` is the packed bit mask for a hardware register field.
- `REGISTER__FIELD__SHIFT` is the field's least-significant bit position.
- Consumers pair these names with matching register-offset macros from the same GFX 7.2 register header set.

## APIs And Data Defined

The public surface is preprocessor constants for composing and decoding GFX 7.2 MMIO or indirect-register values. Major visible register families include:

- Texture/cache policy controls: `TC_CFG_L1_LOAD_POLICY0/1`, `TC_CFG_L1_STORE_POLICY`, `TC_CFG_L2_LOAD_POLICY0/1`, `TC_CFG_L2_STORE_POLICY0/1`, `TC_CFG_L2_ATOMIC_POLICY`, and `TC_CFG_L1/L2_VOLATILE`. Load/store/atomic policy registers pack repeated policy fields across the full 32-bit word.
- TCP watchpoints and cache debug controls: `TCP_WATCH[0-3]_ADDR_H/L` and `TCP_WATCH[0-3]_CNTL` define watched address, mask, VMID, mode, and valid bits.
- Clock-gating controls: `TD_CGTT_CTRL`, `TA_CGTT_CTRL`, `CGTT_TCP_CLK_CTRL`, `CGTT_TCI_CLK_CTRL`, `CGTT_GDS_CLK_CTRL`, `CGTT_VGT_CLK_CTRL`, `CGTT_IA_CLK_CTRL`, and `CGTT_WD_CLK_CTRL` share `ON_DELAY`, `OFF_HYSTERESIS`, and `SOFT_OVERRIDE[7:0]` layouts.
- TCI and GDS controls: `TCI_STATUS`, `TCI_CNTL_1/2`, `GDS_CONFIG`, `GDS_CNTL_STATUS`, `GDS_ENHANCE*`, protection-fault registers, SECDED counters, debug read/write windows, atomics, GWS/OA resource controls, VMID base/size/resource mappings, reset masks, and compute max wave ID.
- GDS debug and performance counters: `GDS_DEBUG_REG0` through `GDS_DEBUG_REG6`, `GDS_PERFCOUNTER[0-3]_SELECT`, `GDS_PERFCOUNTER[0-3]_LO/HI`, and `GDS_PERFCOUNTER0_SELECT1`.
- Draw, DMA, index, primitive, tessellation, geometry-shader, streamout, and shader-stage setup: `VGT_DRAW_INITIATOR`, `VGT_EVENT_INITIATOR`, `VGT_DMA_*`, `VGT_INDEX_TYPE`, `VGT_NUM_*`, `VGT_PRIMITIVE*`, `VGT_GROUP_*`, `VGT_GS_*`, `VGT_CACHE_INVALIDATION`, `VGT_STRMOUT_*`, `VGT_SHADER_STAGES_EN`, `VGT_LS_HS_CONFIG`, `VGT_TF_PARAM`, `IA_MULTI_VGT_PARAM`, ring sizes, and item sizes.
- IA, VGT, and WD status/debug controls: `IA_CNTL_STATUS`, `WD_CNTL_STATUS`, `GFX_PIPE_CONTROL`, `GFX_PIPE_PRIORITY`, `VGT_DEBUG_CNTL/DATA`, `IA_DEBUG_CNTL/DATA`, `WD_DEBUG_CNTL/DATA`, `VGT_CNTL_STATUS`, and primitive-configuration mirrors.
- Large debug-register banks: `WD_DEBUG_REG0` through `WD_DEBUG_REG5`, `IA_DEBUG_REG0` through `IA_DEBUG_REG9`, and `VGT_DEBUG_REG0` through `VGT_DEBUG_REG35`. These expose internal busy flags, FIFO states, handshake bits, counters, state-machine fields, tessellation/ring-processing state, and request/return readiness signals.
- Performance-counter controls and outputs: `VGT_PERFCOUNTER_SEID_MASK`, `VGT_PERFCOUNTER[0-3]_SELECT`, `VGT_PERFCOUNTER[0-1]_SELECT1`, `VGT_PERFCOUNTER[0-3]_LO/HI`, equivalent `IA_PERFCOUNTER*` definitions, and `WD_PERFCOUNTER*` definitions.
- DIDT indirect and per-block power controls: `DIDT_IND_INDEX`, `DIDT_IND_DATA`, and repeated `DIDT_{SQ,DB,TD,TCP}_CTRL0/1/2` plus `DIDT_{SQ,DB,TD,TCP}_WEIGHT0_3`, `WEIGHT4_7`, and `WEIGHT8_11`.

## Control Flow

There is no direct control flow in this chunk. The constants affect runtime behavior only when included by AMD GPU driver code that performs register reads, writes, or read-modify-write operations.

Typical consuming flow is:

1. GFX 7.x driver or power-management code includes `gca/gfx_7_2_sh_mask.h` together with `gca/gfx_7_2_d.h`.
2. Code selects a register offset such as `mmGDS_GWS_VMID0`, `ixDIDT_TCP_CTRL0`, or a VGT/IA/WD register from the matching offset header.
3. The driver shifts a value by `REGISTER__FIELD__SHIFT`, masks it with `REGISTER__FIELD_MASK`, and writes the resulting 32-bit value through MMIO, packet emission, or DIDT indirect helpers.
4. Hardware state changes in the GFX 7.2 texture cache, GDS/GWS/OA, input assembler, vertex grouper/tessellator, work distributor, performance monitor, or DIDT power-management block.

Because these are macros, bad values generally fail silently at compile time and manifest as incorrect hardware programming or broken diagnostics.

## State And Data Effects

The header itself has no mutable C state. It describes mutable hardware state controlled elsewhere.

Hardware state represented by this chunk includes:

- L1/L2 texture-cache load, store, atomic, and volatile policy bits.
- Four TCP address watchpoints scoped by high/low address, mask, VMID, mode, and valid state.
- Clock-gating timing and software override state for texture/data/GDS/VGT/IA/WD blocks.
- GDS memory layout, VMID allocation, GWS and OA resource ownership, GDS atomics, protection-fault reporting, SECDED counters, reset controls, and debug read/write ports.
- Draw initiation, event generation, DMA index fetch, primitive topology, instancing, vertex reuse, tessellation parameters, geometry-shader ring sizing, streamout buffer state, shader-stage enablement, and multi-VGT parameters.
- IA/VGT/WD busy/status signals, debug mux selection, internal FIFO states, per-pipe handshake state, tessellation/fetch/ring debug state, and low/high halves of performance counters.
- DIDT enable/reset/reference-clock controls, min/max power limits, max power delta, interval sizing, long-term ratio, and per-block weight tables for SQ, DB, TD, and TCP.

Names containing `STATUS`, `CNT`, `COMPLETE`, `FAULT`, `DEBUG_DATA`, `PERFCOUNTER*_LO/HI`, `BUSY`, `EMPTY`, `FULL`, `VALID`, `ACK`, `DONE`, or `*_OUT` are likely status/readback-oriented by convention. Names containing `CNTL`, `CONFIG`, `CONTROL`, `RESET`, `EN`, `MASK`, `CLR`, `SELECT`, `MODE`, `BASE`, `SIZE`, `OFFSET`, `OP`, `SRC`, `DST`, `CTRL`, or `WEIGHT` are likely programming/control fields. Access permissions, reset defaults, and write-one-to-clear semantics are not encoded in this sh/mask header.

## Dependencies

- Matching GFX 7.2 register offset definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_d.h`; enum values are in `gfx_7_2_enum.h`.
- Direct include users found in this tree include `amdgpu/gfx_v7_0.c`, `amdgpu/cik.c`, `amdgpu/cik_sdma.c`, `amdgpu/amdgpu_amdkfd_gfx_v7.c`, `amdkfd/kfd_device_queue_manager_cik.c`, `pm/legacy-dpm/kv_dpm.c`, `pm/powerplay/hwmgr/ci_baco.c`, and `pm/powerplay/smumgr/ci_smumgr.c`.
- The DIDT fields in this chunk are actively used by `pm/legacy-dpm/kv_dpm.c` to enable or disable SQ/DB/TD/TCP DIDT blocks through `RREG32_DIDT` and `WREG32_DIDT`.
- Related powerplay code, including `smu7_powertune.c`, programs DIDT control tables using the same field naming convention, but some fields used there are supplied by nearby headers or local compatibility definitions rather than this exact chunk alone.
- GDS VMID/GWS/OA fields are paired with GFX 7 ring setup and packet-emission logic in `gfx_v7_0.c`; later-generation files use similar names but different `gc_*`/`gfx_*` header sets and must not be mixed with GFX 7.2 offsets.
- The source of truth is likely AMD's generated ASIC register database. This file is a generated C projection and does not contain semantic descriptions beyond token names and bit positions.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit mask or shift error can target the wrong hardware field while still compiling.
- The first register in the chunk is incomplete locally: `TC_CFG_L1_LOAD_POLICY0__POLICY_0_*` is immediately before the requested start line. Any completeness check must include the previous chunk.
- Repeated policy fields, VMID arrays, performance counters, and debug registers are copy/paste-sensitive. Similar names often differ only by index, block prefix, or high/low suffix.
- GDS fields configure per-VMID memory and synchronization resources. Wrong base, size, GWS, OA, or reset fields can corrupt isolation between queues or VMIDs.
- Watchpoint fields combine address bits, VMID, mode, and valid state. Setting `VALID` with an unintended address or mask could create confusing debug traps or missed watch events.
- Clock-gating `SOFT_OVERRIDE` fields can hold hardware blocks on or off. Misprogramming may affect power management, idle detection, or block availability.
- Debug-register fields expose internal state and may not be stable ABI for normal driver logic. Using them for functional decisions is riskier than using documented status/control registers.
- DIDT control fields affect dynamic power tuning. Enabling DIDT with wrong min/max power, interval, or weight settings can cause performance or stability regressions.
- Names and spellings are API. Generated tokens such as `CNTR_MODE`, `PERF_SEL1`, `TF_PARAM`, `GWS`, `OA`, `SECDED`, and lowercase debug-signal fragments must not be normalized without updating every macro consumer.

## Unresolved Cross-Chunk References

- Lines 14181-14182 define `TC_CFG_L1_LOAD_POLICY0__POLICY_0_MASK` and `TC_CFG_L1_LOAD_POLICY0__POLICY_0__SHIFT`, so the full `TC_CFG_L1_LOAD_POLICY0` register definition starts before this chunk.
- Earlier TCP, TCA/TCC/TCP buffer, and EDC registers precede this range; the chunk starts after `TCP_EDC_COUNTER` and cannot describe the full texture-cache register group.
- Register offsets, index-space distinctions (`mm*` versus `ix*`), packet register ranges, reset values, and access restrictions are outside this sh/mask chunk and require `gfx_7_2_d.h`, driver call sites, or hardware documentation.
- The debug-register names reveal internal IA/VGT/WD signals, but the state-machine semantics and legal interpretation of those signals are not defined in this header.
- Similar GDS, VGT, IA, WD, and DIDT fields exist in GFX 8 and GC 9+ headers with evolved layouts. Cross-generation compatibility cannot be inferred from this chunk alone.
