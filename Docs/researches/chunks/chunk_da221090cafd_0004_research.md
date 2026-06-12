# Chunk Research: chunk_da221090cafd_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`
Line range: 13905-19051

## Scope and Role

This chunk is a generated-style AMD GFX 8.1 graphics-core register bitfield header segment. It contains only C preprocessor constants: `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` definitions for shader queues, shader resource descriptors, thread-trace packet decoding, shader instruction formats, texture/cache blocks, global data share state, vertex geometry/tessellation front-end state, and work distributor debug state.

The chunk starts in the middle of `SQC_DSM_CNTL`, after the instruction-cache bank A-C fields from the previous chunk, and ends in the middle of `WD_DEBUG_REG7`. It does not define register addresses or executable behavior. Its role is to provide stable bit positions and masks used by AMDGPU code when composing, updating, or decoding 32-bit MMIO register values and hardware packet words for the GFX 8.1 ASIC family.

## Visible API Surface

- `SQC_DSM_CNTL`, `SQ_DSM_CNTL`, `TCC_DSM_CNTL`, `TD_DSM_CNTL`, `TCP_GATCL1_DSM_CNTL`, `TCP_DSM_CNTL`, and `GDS_DSM_CNTL` expose DSM/stress-test style selector and single-write controls for instruction cache, data cache, SGPR, LDS, SP, TCC, TD, TCP, and GDS subblocks.
- `SQ_RANDOM_WAVE_PRI`, `SQ_REG_CREDITS`, and `SQ_FIFO_SIZES` describe shader-queue scheduling priority/randomization, SRBM/command credit accounting, busy/overflow status, and FIFO sizing fields.
- `CC_GC_SHADER_RATE_CONFIG` and `GC_USER_SHADER_RATE_CONFIG` expose double-precision rate, SQC balance disable, and half-LDS controls from privileged and user-facing shader-rate configuration registers.
- `SQ_INTERRUPT_AUTO_MASK`, `SQ_INTERRUPT_MSG_CTRL`, `SQ_INTERRUPT_WORD_CMN`, `SQ_INTERRUPT_WORD_AUTO`, and `SQ_INTERRUPT_WORD_WAVE` define interrupt mask, stall, auto/wave interrupt packet, context-id, shader-engine/shader-array, CU, SIMD, wave-id, and timestamp bitfields.
- `SQ_PERFCOUNTER_CTRL`, `SQ_PERFCOUNTER_MASK`, `SQ_PERFCOUNTER_CTRL2`, `SQ_PERFCOUNTER0-15_LO`, `SQ_PERFCOUNTER0-15_HI`, and `SQ_PERFCOUNTER0-15_SELECT` define shader-stage enable bits, counter rate/flush behavior, shader-array masks, force enable, 64-bit counter storage, perf event selection, SQC bank/client masks, SPM mode, SIMD mask, and perf mode.
- `CC_SQC_BANK_DISABLE` and `USER_SQC_BANK_DISABLE` provide per-SQC bank-disable masks for four SQC instances.
- `CGTT_SQ_CLK_CTRL`, `CGTT_SQG_CLK_CTRL`, `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`, `CGTT_SX_CLK_CTRL0-4`, `TCC_CGTT_SCLK_CTRL`, `TCA_CGTT_SCLK_CTRL`, `TD_CGTT_CTRL`, `TA_CGTT_CTRL`, `CGTT_TCP_CLK_CTRL`, `CGTT_TCI_CLK_CTRL`, `CGTT_GDS_CLK_CTRL`, `CGTT_VGT_CLK_CTRL`, `CGTT_IA_CLK_CTRL`, and `CGTT_WD_CLK_CTRL` expose clock-gating delay, hysteresis, disable, override, and reserved fields for many graphics subblocks.
- `SQ_POWER_THROTTLE`, `SQ_POWER_THROTTLE2`, `SQ_TIME_HI`, and `SQ_TIME_LO` define shader power throttling, min/max power level controls, and 64-bit time split fields.
- `SQ_THREAD_TRACE_BASE`, `BASE2`, `SIZE`, `MASK`, `USERDATA_0-3`, `MODE`, `CTRL`, `TOKEN_MASK`, `TOKEN_MASK2`, `PERF_MASK`, `WPTR`, `STATUS`, `CNTR`, and `HIWATER` describe thread-trace buffer setup, token filtering, stall/drop behavior, shader-engine targeting, wrap/interrupt behavior, write pointer, busy/full status, counters, and high-water mark.
- `SQ_THREAD_TRACE_WORD_*` definitions decode emitted trace packet words, including common token type/timestamp fields, instruction PC/userdata/timestamp splits, wave-start metadata, register events, CS register events, event tokens, issue tokens, and perf counter token payloads.
- `SQ_LB_CTR_CTRL` and `SQ_LB_DATA_*` expose lightweight counter control and 32-bit ALU/TEX cycle and stall data fields.
- `SQC_EDC_CNT`, `SQ_EDC_SEC_CNT`, `SQ_EDC_DED_CNT`, `SQ_EDC_INFO`, `TCC_EDC_CNT`, `TCP_EDC_CNT`, `TCP_ATC_EDC_GATCL1_CNT`, `SQC_ATC_EDC_GATCL1_CNT`, `GDS_EDC_CNT`, `GDS_EDC_GRBM_CNT`, and `GDS_EDC_OA_DED` define correctable/double-error counters and source-identifying fields for shader, cache, ATC/GATCL1, and GDS error reporting.
- `SQ_BUF_RSRC_WORD0-3`, `SQ_IMG_RSRC_WORD0-7`, `SQ_IMG_SAMP_WORD0-3`, `SQ_FLAT_SCRATCH_WORD0-1`, `SQ_M0_GPR_IDX_WORD`, `SH_MEM_BASES`, `SH_MEM_APE1_BASE`, `SH_MEM_APE1_LIMIT`, `SH_MEM_CONFIG`, `SH_HIDDEN_PRIVATE_BASE_VMID`, and `SH_STATIC_MEM_CONFIG` describe shader-visible resource descriptor, sampler, scratch, memory aperture, private base VMID, and memory configuration bit layouts.
- `SQ_IND_INDEX`, `SQ_CMD`, `SQ_IND_DATA`, `SQ_REG_TIMESTAMP`, `SQ_CMD_TIMESTAMP`, `SQ_HV_VMID_CTRL`, `SQ_WREXEC_EXEC_LO`, and `SQ_WREXEC_EXEC_HI` provide indirect debug/register access, command, timestamp, hypervisor VMID, and wave execution write masks.
- `SQ_WAVE_*` registers expose wave instruction, PC, issue-buffer debug, exec mask, status, mode, trap status, hardware id, GPR/LDS allocation, M0, trap base/memory address, and TTMP0-11 fields.
- `SQ_DEBUG_STS_GLOBAL`, `SQ_DEBUG_STS_GLOBAL2`, `SQ_DEBUG_STS_GLOBAL3`, `SQ_DEBUG_STS_LOCAL`, and `SQ_DEBUG_CTRL_LOCAL` define global/local shader debug busy, wave-stall, VMID, and trap-mask status/control fields.
- `SQ_SOP2`, `SQ_VOP1`, `SQ_MTBUF_1`, `SQ_EXP_1`, `SQ_MUBUF_1`, `SQ_SMEM_1`, `SQ_INST`, `SQ_EXP_0`, `SQ_MUBUF_0`, `SQ_VOP_SDWA`, `SQ_VOP3_0`, `SQ_VOP2`, `SQ_MTBUF_0`, `SQ_SOPP`, `SQ_FLAT_0`, `SQ_VOP3_0_SDST_ENC`, `SQ_MIMG_1`, `SQ_SOP1`, `SQ_SOPC`, `SQ_FLAT_1`, `SQ_DS_1`, `SQ_VOP3_1`, `SQ_SMEM_0`, `SQ_MIMG_0`, `SQ_SOPK`, `SQ_DS_0`, `SQ_VOP_DPP`, `SQ_VOPC`, and `SQ_VINTRP` define instruction encoding masks for scalar, vector, buffer, image, export, flat, LDS/data-share, DPP, and interpolation instruction formats.
- `SX_DEBUG_BUSY*`, `SX_DEBUG_1`, `SX_PERFCOUNTER*`, `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, and `SX_MRT0-7_BLEND_OPT` cover shader export debug busy state, perf counters, pixel-shader down-conversion, blend epsilon, blend optimization control, and per-MRT optimization fields.
- `TCC_*`, `TCA_*`, `TA_*`, `TD_*`, `TCP_*`, `TC_CFG_*`, `TCI_*`, and `TCP_WATCH*` define texture cache controller/arbiter, texture address/data, TCP invalidation/status/control, channel steering, address config, credits, perf counters, buffer hashing, load/store/atomic/volatile policies, watchpoint addresses/control, and cache-interface control/status fields.
- `GDS_*` definitions cover GDS configuration, status, protection faults, VM faults, debug registers, read/write and burst data paths, atomics, global wave sync resources, ordered append counters/address/incdec/ring size, perf counters, per-VMID base/size/GWS/OA allocation, GWS reset masks, OA reset controls, context-switch counters, and CGPG restore state.
- `CS_COPY_STATE` and `GFX_COPY_STATE` expose graphics/compute copy-state fields.
- `VGT_*`, `IA_*`, `CC_GC_SHADER_ARRAY_CONFIG`, `GC_USER_SHADER_ARRAY_CONFIG`, and `GFX_PIPE_CONTROL` define input assembler, DMA/index/draw initiation, primitive type/count, vertex bounds, reuse/deallocation, tessellation, geometry-shader mode and ring sizing, streamout, shader-stage enable, LDS/HS configuration, multi-VGT parameters, pipe control, and front-end debug/status fields.
- `WD_CNTL_STATUS`, `WD_ENHANCE`, `WD_DEBUG_CNTL`, `WD_DEBUG_DATA`, `WD_QOS`, `CC_GC_PRIM_CONFIG`, `GC_USER_PRIM_CONFIG`, and `WD_DEBUG_REG0-7` describe work distributor status, enhanced mode, debug mux/data, draw stall, primitive config, FIFO/status, DMA/draw pipeline, IA/IA1 handshake, dual-IA mode, and shader-engine arbiter debug fields.

## Control Flow

There is no C runtime control flow in this chunk. Consumers include this header and use the macros as compile-time constants.

The implied access pattern is:

1. Select a register address from a companion GFX 8.1 offset/header file.
2. Compose, mask, or decode a field value using `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
3. Read, write, or update the hardware register through AMDGPU register helpers, debugfs/perf paths, GPU initialization code, command submission support, or diagnostics code outside this chunk.

The only sequencing visible here is hardware-protocol sequencing implied by field names. Examples include thread-trace setup before enabling capture, cache invalidate/writeback before checking completion, perf counter select/control before reading low/high values, GDS read/write/burst/atomic address and data pairings, and VGT/IA/WD front-end programming before draw dispatch.

## State Model

- All state described here is hardware register state or hardware packet-word layout, not C-owned memory.
- Most fields are 32-bit MMIO bitfields. Full-width masks appear for raw data/counter/payload registers such as counter low/high words, resource base addresses, trace payload data, GDS read/write data, streamout sizes/offsets, and debug data.
- Repeated indexed hardware is represented by repeated macro families:
  - `SQ_PERFCOUNTER0-15` counters and selectors.
  - `SQ_THREAD_TRACE_USERDATA_0-3` and many two-word trace token definitions.
  - `SQ_WAVE_TTMP0-11`.
  - `SX_PERFCOUNTER0-3`, `TCC/TCA/TCP/GDS_PERFCOUNTER0-3`, and corresponding select/select1/lo/hi registers.
  - `TCP_WATCH0-3` watchpoints.
  - `GDS_VMID0-15_BASE`, `GDS_VMID0-15_SIZE`, `GDS_GWS_VMID0-15`, and `GDS_OA_VMID0-15`.
  - `GDS_PS0-7_CTXSW_CNT0-3` per pixel-shader context-switch counters.
  - `VGT_STRMOUT_BUFFER_*_0-3`, `VGT_GSVS_RING_OFFSET_1-3`, and `VGT_GS_VERT_ITEMSIZE(_1-3)`.
  - `WD_DEBUG_REG0-7` debug/state snapshots, with the final register continuing outside the chunk.
- Naming follows the generated convention consistently, including repeated words such as `MASK_MASK` for fields whose hardware field name is itself `MASK`.
- Several registers expose `RESERVED`, `UNUSED`, `SPARE`, or numbered spare fields. These still have masks and shifts, but consumers should preserve them unless hardware documentation explicitly says otherwise.
- Many fields encode queue, VMID, ME, pipe, shader-engine, shader-array, CU, SIMD, wave, ring, and resource indices. These fields tie register state directly to the GPU execution and scheduling model.

## Dependencies and Integration Points

- This header depends on companion register offset/address headers for GFX 8.1. The visible chunk only supplies masks and shifts.
- AMDGPU register helper macros/functions outside this chunk are expected to use these constants for field packing and unpacking.
- SQ/SQC macros integrate with shader setup, debugging, wave inspection, cache maintenance, EDC reporting, performance monitoring, and RLC/firmware diagnostic paths.
- Thread-trace control and packet-word macros integrate with GPU profiling and trace decoders. The `SQ_THREAD_TRACE_WORD_*` definitions are as much a data format contract as an MMIO register contract.
- Instruction-encoding macros integrate with diagnostic decode paths or tools that need to parse raw GCN instruction words.
- SX, TCC, TCA, TA, TD, TCP, TCI, and TC policy macros integrate with texture/cache configuration, perf counters, cache invalidation, memory policy programming, watchpoints, and clock gating.
- GDS macros integrate with graphics/compute queue setup, GWS/OA resource allocation, atomics, protection-fault reporting, context switching, and global data share debug/perf code.
- VGT/IA/WD macros integrate with draw/DMA packet setup, primitive assembly, tessellation, streamout, geometry shader rings, shader-stage enablement, multi-VGT configuration, front-end status polling, and debug data collection.
- Hardware-derived field names are an ABI-like contract with existing driver code and firmware/hardware documentation; renaming or normalizing them would break consumers that include this header by symbol.

## Risks and Invariants

- A one-bit mask or shift error can program the wrong hardware field. This is especially risky in repeated families such as `SQ_PERFCOUNTER0-15_SELECT`, `GDS_VMID0-15_*`, `GDS_PS0-7_CTXSW_CNT*`, `SX_MRT0-7_BLEND_OPT`, and streamout buffer fields.
- The chunk begins mid-register at `SQC_DSM_CNTL`; any merged report or generator validation must combine prior lines for the complete instruction-cache bank A-C field set.
- The chunk ends mid-register at `WD_DEBUG_REG7`; fields for SE1, spares, arbiter state, event/eop flags, and final busy bits continue in the next chunk.
- Status, busy, overflow, complete, fault, error, trap, interrupt, invalidate, reset, and stall fields may have write-sensitive semantics outside this header. Consumers must not blindly read-modify-write registers whose bits are write-one-to-clear, command-trigger, or handshake bits.
- Clock-gating, power-throttle, reset/debug, shader-stage enable, cache-invalidate, and front-end configuration fields can affect live GPU execution. Incorrect sequencing could cause hangs, corrupted traces, invalid counters, or broken draws.
- Low/high counter and address pairs must be treated coherently. Reading or writing split 64-bit values without the hardware-prescribed order can yield torn values.
- Resource descriptor and instruction encoding fields are data-layout contracts. Incorrect masks can corrupt shader-visible descriptors or produce invalid instruction decoding even if no MMIO write occurs.
- Reserved, unused, and spare fields should generally be preserved. Writing arbitrary values into them can violate hardware requirements.
- Full-width masks such as `0xffffffff` should be handled as unsigned 32-bit quantities to avoid signed-extension or truncation mistakes in consumers.

## Unresolved Cross-Chunk References

- Lines before 13905 contain the start of `SQC_DSM_CNTL`, including `SEL_DATA_ICACHE_BANKA`, `EN_SINGLE_WR_ICACHE_BANKA`, bank B, bank C, and `SEL_DATA_ICACHE_BANKD`. This chunk only sees the tail of that register.
- Companion offset/address definitions for every register in this chunk are outside the requested line range, likely in another generated GFX 8.1 register header.
- Consumer code that determines access ordering, write-one-to-clear behavior, register locking, and firmware interaction is outside this chunk.
- Thread-trace, wave-debug, instruction-decode, GDS allocation, perf-counter, cache-policy, and VGT/WD initialization semantics require cross-reference with AMDGPU driver code and hardware documentation not present here.
- `WD_DEBUG_REG7` continues after line 19051 with additional field definitions; the complete debug-register interpretation needs the next chunk.
- Later chunks are expected to continue WD/front-end debug registers and any remaining GFX 8.1 mask definitions through the end of this oversized header.
