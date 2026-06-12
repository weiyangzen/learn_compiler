# Chunk Research: chunk_cfa0aff0ea68_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 2533-4998

## Scope

This chunk is a generated AMD GC 12.1.0 register bitfield header segment. It contains preprocessor constants only: every visible hardware field is exposed as a `__SHIFT` macro and a matching `__MASK` macro. There are no C functions, structs, enums, runtime branches, or direct hardware accesses in this range.

The requested range starts inside the `SDMA0_SDMA_QUEUE6_SCHEDULE_CNTL` definition, continues through the tail of SDMA0 queue 6, full SDMA0 queue 7-9 blocks, SDMA0 virtualization/context/performance/power blocks, then enters the second SDMA instance (`SDMA1_SDMA_*`) and ends inside `SDMA1_SDMA_QUEUE0_RB_CNTL`.

## APIs Defined In This Chunk

The API surface is the generated macro namespace consumed by AMDGPU/AMDKFD register programming code:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

Callers combine these constants with register offset macros from paired generated headers and helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32`, `RREG32`, and SOC15 register accessors outside this file.

### SDMA0 Queue Blocks

Lines 2533-2677 complete the visible tail of `SDMA0_SDMA_QUEUE6`:

- `SCHEDULE_CNTL` masks for global/process/local scheduling IDs and context quantum are visible, but the matching shifts begin before this chunk.
- `IB_SUB_REMAIN`, `PREEMPT`, `RB_WPTR_POLL_ADDR_LO/HI`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, `CONTEXT_SWITCH_STATUS`, `MIDCMD_CNTL`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, utilization counters, wait threshold, MQD base/control, `CONTEXT_STATUS`, and dummy registers are fully visible.
- Queue 6 status fields expose VM/page/timeout/hang/doorbell/ECC/write-pointer exceptions plus selected/idle/expired/exception/context-switch/preempt/write-pointer-update state.

Lines 2678-3403 define full repeated blocks for `SDMA0_SDMA_QUEUE7`, `SDMA0_SDMA_QUEUE8`, and `SDMA0_SDMA_QUEUE9`:

- Ring-buffer control and addressing: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_LO`, and `RB_RPTR_ADDR_HI`.
- Indirect-buffer control and addressing: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, and `IB_SIZE`.
- Doorbell and scheduling fields: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `CSA_ADDR_LO/HI`, and `SCHEDULE_CNTL`.
- Queue execution and preemption state: `IB_SUB_REMAIN`, `PREEMPT`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, `CONTEXT_SWITCH_STATUS`, `MIDCMD_CNTL`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, utilization counters, wait threshold, MQD base/control, and `CONTEXT_STATUS`.

The repeated queue shape represents per-queue hardware state for SDMA queue enablement, ring/IB pointers, write-pointer polling, queue VMID/privilege, AQL packet mode, preemption, mid-command save/restore payload, and context-switch diagnostics.

### SDMA0 Virtualization, Context, And Public Register Maps

Lines 3406-3757 cover SDMA0 hypervisor/context metadata:

- `SDMA0_SDMA_VM_CTX_LO/HI`, `ACTIVE_FCN_ID`, `VM_CTX_CNTL`, and `VIRT_RESET_REQ` define VM context address, active VF/PF identity, VMID/privilege/memory type fields, busy status reporting, and virtual reset request bits.
- `SDMA0_SDMA_CONTEXT_REG_TYPE0/1/2` define bitmaps describing which queue context registers belong to context register save/restore groups. The visible type0/type1 maps are queue0-specific and cover queue ring, IB, doorbell, CSA, scheduling, preemption, AQL, mid-command, utilization, MQD, and context status registers.
- `SDMA0_SDMA_PUB_REG_TYPE0/1/2/3` define public register-type bitmaps for SDMA0 global registers: decode start, MCU controls, ucode revision, timestamps, power/control/cache/status registers, UTCL1, freeze, queue status/reset/dequeue, RAS, poison, invalid-address, IOV, interrupt, and clock-gating registers.
- `SDMA0_SDMA_VM_CNTL`, `MCU_CNTL`, `IC_BASE_LO/HI`, `IC_BASE_CNTL`, `IC_OP_CNTL`, and `IC_CNTL` expose VM command, MCU halt/reset/debug, instruction-cache base address/control, cache invalidate/prime, and auto-prime controls.

### SDMA0 PSP, Performance, And Power Blocks

Lines 3760-4024 cover smaller SDMA0 decoder blocks:

- `SDMA0_SDMA_MCU_DM_FROM_RST_ADDR_OFFSET` exposes a full-width data field for the PSP-facing reset-address offset register.
- `SDMA0_SDMA_PERFCNT_PERFCOUNTER0_CFG` through `PERFCOUNTER2_CFG` define performance counter select/end/mode/enable/clear fields.
- `SDMA0_SDMA_PERFCNT_PERFCOUNTER_RSLT_CNTL` controls selected result counter, start/stop triggers, enable-any, clear-all, and stop-on-saturate behavior.
- `SDMA0_SDMA_PERFCNT_MISC_CNTL` exposes a command opcode field.
- `SDMA0_SDMA_PERFCOUNTER0_SELECT` through `PERFCOUNTER5_SELECT1` define selectable event and counter mode fields for six SDMA performance counters, including SPM mode on the primary select registers.
- `SDMA0_SDMA_PERFCNT_PERFCOUNTER_LO/HI` and `SDMA0_SDMA_PERFCOUNTER0_LO/HI` through `PERFCOUNTER5_LO/HI` expose 32-bit result halves, with the perfcnt high register also carrying a compare value in the upper half.
- `SDMA0_GFX_ICG_SDMA_CTRL` defines clock-gating soft override bits for SDMA sub-blocks and a clock hysteresis field.

### SDMA1 Global Block

Lines 4027-4983 begin the second SDMA instance, `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmadec:1`, and define SDMA1-wide control/status/state fields:

- Identity, firmware, timestamp, and power/control: `DEC_START`, `MCU_MISC_CNTL`, `UCODE_REV`, global timestamp low/high, `POWER_CNTL`, and `CNTL`.
- `SDMA1_SDMA_CNTL` exposes trap, data/fence swap, mid-command preempt, PIO done ACK, CP/MES synchronization and interrupts, page fault/null/retry timeout interrupts, channel perf counter enable, world switch, context-empty/frozen/IB-preempt/RB-preempt interrupts.
- Tuning and cache fields: `CHICKEN_BITS`, `CACHE_CNTL`, `CNTL1`, `HBM_PAGE_CONFIG`, `PROCESS_QUANTUM0/1`, `WATCHDOG_CNTL`, `ATOMIC_CNTL`, `ATOMIC_PERMS_CNTL`, `ATOMIC_PREOP_LO/HI`, `DCC_CNTL`, `CRD_CNTL`, and `RLC_CGCG_CTRL`.
- Fetch and program state: `RB_RPTR_FETCH`, `RB_RPTR_FETCH_HI`, `IB_OFFSET_FETCH`, and `PROGRAM`.
- Status and scheduling: `STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, `STATUS5_REG`, `STATUS6_REG`, `STATUS7_REG`, `STATUS8_REG`, `QUEUE_STATUS0/1`, `GLOBAL_QUANTUM`, `QUEUE_RESET_REQ`, and `QUEUE_DEQUEUE_REQUEST`.
- Translation/cache/fault state: `UTCL1_WARMUPL2_CNTL`, `UTCL1_CNTL`, `UTCL1_WATERMK`, `UTCL1_TIMEOUT`, `UTCL1_PAGE`, `UTCL1_CACHE_CNTL`, `UTCL1_RD_STATUS`, `UTCL1_WR_STATUS`, `UTCL1_INV0/1/2`, `UTCL1_RD_XNACK0/1`, and `UTCL1_WR_XNACK0/1`.
- Error, virtualization, and diagnostics: `EXTERNAL_FROZEN`, `FREEZE_TRIGGER`, `ERROR_LOG`, public dummy registers, `MCU_COUNTER`, `GPU_IOV_VIOLATION_LOG`, `AQL_STATUS`, `TLBI_GCR_CNTL`, `INT_STATUS`, `GPU_IOV_VIOLATION_LOG2`, invalid-address low/high/source, clock-gating status, scratch RAM data/address, timestamp capture control, `CE_CTRL`, `RAS_STATUS`, `POISON_INFO`, and `MEMHUB_CNTL`.

### SDMA1 Queue0 Start

Lines 4984-4998 start `SDMA1_SDMA_QUEUE0_RB_CNTL` and define only the first ring-buffer-control shifts plus the first three masks:

- Visible shifts: `RB_ENABLE`, `RB_SIZE`, `WPTR_POLL_ENABLE`, `RB_SWAP_ENABLE`, `WPTR_POLL_SWAP_ENABLE`, `MCU_WPTR_POLL_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, `RPTR_WRITEBACK_TIMER`, `RB_PRIV`, and `RB_VMID`.
- Visible masks: `RB_ENABLE`, `RB_SIZE`, and `WPTR_POLL_ENABLE`.
- The remaining `RB_CNTL` masks and the rest of queue0 are outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only practical flow is compile-time inclusion: once this header is included, the macros become available to C translation units that program or decode the corresponding SDMA registers.

Runtime control flow that depends on these macros is outside this file:

- Queue setup code packs ring, indirect-buffer, doorbell, VMID, and writeback fields before writing SDMA queue registers.
- Scheduler, preemption, and context-switch paths read/write queue status, preempt, AQL, MQD, CSA, and mid-command registers.
- Reset and hang recovery paths read idle/status/watchdog fields and may set queue reset/dequeue/preempt bits.
- Fault, interrupt, RAS, SR-IOV, and GPUVM paths decode UTCL1, XNACK, invalid-address, IOV, poison, RAS, and interrupt-status fields.
- Performance and power-management paths program counter select/config/result controls and clock-gating overrides/status fields.

## State And Data Effects

This chunk has no direct state mutation. It defines numeric constants for fields in memory-mapped hardware registers.

The represented hardware state includes:

- Per-queue SDMA0 queue 6-9 ring-buffer state, including enablement, base addresses, read/write pointers, pointer writeback, pointer polling, privilege, VMID, doorbells, CSA address, MQD address, scheduling IDs, and wait thresholds.
- Per-queue SDMA0 execution state, including IB base/offset/size, IB preemption, AQL packet mode, minor pointer update enablement, context switch status, mid-command control/data save state, utilization counters, and exception bits.
- SDMA0 virtualization state, including VM context address/control, active VF/PF identifiers, virtual reset request bits, and register grouping masks for context/public register save/restore.
- SDMA0 performance and power state, including event selection, counter modes, trigger behavior, saturation behavior, counter values, and clock-gating soft overrides.
- SDMA1 global runtime state, including firmware revision, timestamps, engine control bits, interrupt enables, cache/translation policy, freeze state, scheduling quantum, queue status, watchdog settings, atomics, DCC behavior, and clock-gating status.
- SDMA1 memory translation/fault state, including UTCL1 watermarks, invalidation control, XNACK fault address/vector/VMID fields, invalid address logging, TLBI/GCR credits, IOV violation logs, RAS status, poison information, and memhub speculative read mode.
- SDMA1 queue management state for queues 0-9 at the global status/reset/dequeue level, plus the beginning of queue0 ring-control state.

## Dependencies

- Register address offsets are not defined in this `*_sh_mask.h` chunk. Consumers need the paired GC 12.1.0 offset headers, generated register declarations, or SOC15 register tables to know which MMIO address each field belongs to.
- The macros are intended for AMDGPU/AMDKFD helper APIs that apply masks and shifts consistently, especially `REG_SET_FIELD`/`REG_GET_FIELD` and `RREG32`/`WREG32` style accessors.
- The header depends on generated naming consistency across ASIC-specific register files. Similar SDMA field names appear in other GC/IP-version headers, but field positions are an ASIC ABI and must match the active hardware version.
- The meaning of many fields is only inferable from generated names here. Access type, reset value, sequencing constraints, and legal value ranges are outside this chunk, likely in AMD register specifications or generator inputs.

## Risks And Invariants

- The chunk boundaries split register definitions. The first visible lines are masks for `SDMA0_SDMA_QUEUE6_SCHEDULE_CNTL` whose shifts are immediately before line 2533, and the final lines are a partial `SDMA1_SDMA_QUEUE0_RB_CNTL`.
- These masks and shifts are hardware ABI constants. A single wrong bit position can corrupt queue setup, cause DMA hangs, lose interrupts, misreport faults, or violate VMID/VF isolation.
- Many queue blocks are highly repetitive. Mechanical deduplication outside the generator would be risky because even small per-queue or per-instance differences may be intentional.
- Address fields encode alignment in their shifts and masks. Several low address fields start at bit 2, instruction-cache base low starts at bit 12, and high address fields can be full-width or narrower in adjacent blocks. Callers must not treat all address fields as raw unshifted 32-bit halves.
- VMID, VFID, VF/PF, privilege, IOV violation, RAS, poison, and invalid-address fields are security and reliability sensitive in GPU virtualization and process isolation paths.
- Doorbell, write-pointer polling, read-pointer writeback, MQD, and CSA fields must stay coherent with queue memory allocation and CPU/GPU-visible buffers.
- UTCL1, XNACK, TLBI/GCR, cache, DCC, and memhub fields affect translation, coherency, and fault handling. Incorrect programming or decoding can hide real page faults or create subtle memory ordering/corruption issues.
- Reserved masks are exposed as macros in several registers. Driver code should preserve reserved bits according to the hardware programming model rather than assuming they are safe scratch bits.
- Numeric masks use an `L` suffix. Normal kernel register helpers should keep operations at the expected register width and avoid signedness surprises.

## Unresolved Cross-Chunk References

- The `SDMA0_SDMA_QUEUE6_SCHEDULE_CNTL` shift macros and earlier queue6 ring/IB/doorbell definitions are before line 2533.
- The remaining `SDMA1_SDMA_QUEUE0_RB_CNTL` masks and the rest of SDMA1 queue0 are after line 4998.
- SDMA0 queue0-5 definitions and SDMA1 queue blocks beyond the queue0 start are outside this requested range.
- Register offset definitions, access permissions, reset values, and generated source database metadata are outside this `*_sh_mask.h` chunk.
- Actual driver programming sequences, required ordering, polling loops, reset flows, and interrupt handlers are in AMDGPU/AMDKFD source files that include this header, not in the header itself.
