# Chunk Research: chunk_f5008992f57e_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 2604-5197

## Scope

This chunk is a generated AMD GPU register bitfield header segment for the GC 10.1.0 SDMA register space. It contains preprocessor constants only: each hardware register field is exposed as a `__SHIFT` macro and a matching `__MASK` macro. There are no C functions, structs, enums, or runtime statements in this range.

The line range starts inside `SDMA0_RLC7_RB_CNTL`, after the first few ring-buffer-control field shifts have already appeared in the previous chunk, then finishes inside `SDMA1_RLC6_IB_CNTL`, before the corresponding masks and following RLC6 indirect-buffer fields. Most of the chunk covers the `gc_sdma1_sdma1dec` address block plus one trailing SDMA0 RLC7 queue block.

## APIs Defined In This Chunk

The API surface is the macro namespace consumed by AMDGPU and AMDKFD register programming code. Names follow:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

Callers combine these constants with register-offset headers and helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32`, and `RREG32` outside this file.

### SDMA0 RLC7 Queue Tail

Lines 2604-2788 complete most of the SDMA0 RLC7 queue field contract:

- `SDMA0_RLC7_RB_CNTL` fields for read-pointer writeback swap/timer, ring privilege, VMID, and writeback-idle status are visible here; the chunk begins after the initial `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, and `RPTR_WRITEBACK_ENABLE` shifts.
- Ring buffer base/read/write pointer macros expose low and high address or offset registers: `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, and `RB_WPTR_HI`.
- Write-pointer polling registers define enable, swap, F32 polling, polling frequency, idle poll count, and poll-address fields.
- Indirect-buffer registers define `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, and `IB_SIZE`.
- Queue control/status fields cover skip count, context status, doorbell enable/capture, write-pointer update failure/pending state, watermark limits, doorbell offset, context-save-area address, indirect-buffer sub-remaining size, preemption, dummy data, AQL packet control, minor pointer updates, and mid-command data/control registers.

### SDMA1 Global Decoder Block

Lines 2791-3615 begin `// addressBlock: gc_sdma1_sdma1dec` and define SDMA1-wide control, status, address translation, performance, and diagnostic bitfields:

- Power-management and clocking: `SDMA1_PG_CNTL`, `SDMA1_PG_CTX_LO`, `SDMA1_PG_CTX_HI`, `SDMA1_PG_CTX_CNTL`, `SDMA1_POWER_CNTL`, `SDMA1_CLK_CTRL`, and `SDMA1_POWER_CNTL_IDLE`.
- Main SDMA control: `SDMA1_CNTL` exposes trap, UTC L1, semaphore-wait interrupt, data/fence swap, mid-command preemption, page interrupt, channel performance counter, world-switch, auto context switch, context-empty interrupt, frozen interrupt, and IB-preempt interrupt bits.
- Engine tuning and workaround-style fields: `SDMA1_CHICKEN_BITS`, `SDMA1_CHICKEN_BITS_2`, `SDMA1_RD_BURST_CNTL`, `SDMA1_HBM_PAGE_CONFIG`, `SDMA1_BA_THRESHOLD`, `SDMA1_RELAX_ORDERING_LUT`, `SDMA1_CRD_CNTL`, `SDMA1_TLBI_GCR_CNTL`, `SDMA1_TILING_CONFIG`, and `SDMA1_HASH`.
- Address configuration and fetch state: `SDMA1_GB_ADDR_CONFIG`, `SDMA1_GB_ADDR_CONFIG_READ`, `SDMA1_RB_RPTR_FETCH_HI`, `SDMA1_RB_RPTR_FETCH`, `SDMA1_IB_OFFSET_FETCH`, `SDMA1_PHYSICAL_ADDR_LO`, `SDMA1_PHYSICAL_ADDR_HI`, `SDMA1_HOLE_ADDR_LO`, and `SDMA1_HOLE_ADDR_HI`.
- Runtime status: `SDMA1_STATUS_REG`, `SDMA1_STATUS1_REG`, `SDMA1_STATUS2_REG`, and `SDMA1_STATUS3_REG` expose idle, full/empty FIFO, command, memory request, semaphore, interrupt, VM command, TLBI/GCR, invalidation, queue match, and queue-id state fields.
- Firmware/debug controls: `SDMA1_PROGRAM`, `SDMA1_UCODE_CHECKSUM`, `SDMA1_F32_CNTL`, `SDMA1_F32_COUNTER`, `SDMA1_FREEZE`, `SDMA1_PHASE0_QUANTUM`, `SDMA1_PHASE1_QUANTUM`, `SDMA1_PHASE2_QUANTUM`, `SDMA1_ID`, and `SDMA1_VERSION`.
- Error detection and atomic controls: `SDMA1_EDC_CONFIG`, `SDMA1_EDC_COUNTER`, `SDMA1_EDC_COUNTER_CLEAR`, `SDMA1_ATOMIC_CNTL`, `SDMA1_ATOMIC_PREOP_LO`, and `SDMA1_ATOMIC_PREOP_HI`.
- UTCL1 translation/cache fields: `SDMA1_UTCL1_CNTL`, `SDMA1_UTCL1_WATERMK`, `SDMA1_UTCL1_RD_STATUS`, `SDMA1_UTCL1_WR_STATUS`, `SDMA1_UTCL1_INV0`, `SDMA1_UTCL1_INV1`, `SDMA1_UTCL1_INV2`, `SDMA1_UTCL1_RD_XNACK0`, `SDMA1_UTCL1_RD_XNACK1`, `SDMA1_UTCL1_WR_XNACK0`, `SDMA1_UTCL1_WR_XNACK1`, `SDMA1_UTCL1_TIMEOUT`, and `SDMA1_UTCL1_PAGE`.
- Performance monitoring: `SDMA1_PERFMON_CNTL`, result registers, tag delay range, `SDMA1_PERFCOUNTER0_*`, and `SDMA1_PERFCOUNTER1_*`.
- Logging/status placeholders: `SDMA1_GPU_IOV_VIOLATION_LOG` has only a register comment in this chunk, while `SDMA1_GPU_IOV_VIOLATION_LOG2` defines `INITIATOR_ID`; `SDMA1_INT_STATUS` exposes the full interrupt-status data word; `SDMA1_AQL_STATUS` exposes complete-signal and invalid-command empty indicators.

### SDMA1 Queue Blocks

Lines 3616-5197 define repeated queue programming surfaces for SDMA1 GFX, PAGE, and RLC queues:

- Full queue blocks are visible for `SDMA1_GFX`, `SDMA1_PAGE`, and `SDMA1_RLC0` through `SDMA1_RLC5`.
- A partial `SDMA1_RLC6` block begins at line 5139 and is visible through the `CMD_VMID` shift in `SDMA1_RLC6_IB_CNTL` at line 5197.
- Each full queue block follows the same shape: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, status, watermark, doorbell offset, CSA address, IB sub-remaining size, preempt, dummy register, write-pointer poll address, AQL control, minor pointer update, `MIDCMD_DATA0` through `MIDCMD_DATA8`, and `MIDCMD_CNTL`.
- `SDMA1_GFX` additionally has `SDMA1_GFX_CONTEXT_CNTL__RESUME_CTX`, which is not present in the repeated PAGE/RLC blocks visible here.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is preprocessor availability: including this header makes the listed constants available to whichever C translation unit includes it.

The practical driver control flow that uses these macros is outside the chunk:

- Initialization code writes control registers by packing values with the `__SHIFT` and `__MASK` constants.
- Runtime queue management updates read/write pointers, doorbells, indirect-buffer addresses, AQL fields, context save area addresses, and preemption controls.
- Interrupt, reset, hang-detection, virtualization, and debug paths read status and error registers and decode fields with these masks.

## State And Data Effects

This chunk has no direct state mutation. It defines numeric constants for manipulating hardware state located in memory-mapped registers.

The hardware state represented by these bitfields includes:

- SDMA1 global enablement and interrupt policy, including trap, UTC L1, page interrupt, context-empty interrupt, frozen interrupt, and IB preempt interrupt bits.
- Power, clock, memory, and scheduling state, including power-gating requests/status, clock soft overrides, quantum fields, burst controls, credits, and relaxed-ordering controls.
- Ring-buffer and indirect-buffer state for SDMA queues, including base addresses, pointer offsets, pointer polling, writeback, ring VMID, ring privilege, IB VMID, IB base/size, and skip counts.
- Queue execution and context state, including selected/idle/expired/exception, context-switch readiness, preempted/preempt-disable, doorbell capture, write-pointer update failures, watermarks, CSA address, preemption request, AQL enable/packet size/packet step, and mid-command save/restore data.
- Translation/cache and fault state, including UTCL1 redo, invalidation, watermarks, page fault/null, XNACK address/vector/VMID, timeout, page attributes, VMID invalidation vectors, and physical-address validity.
- Error, performance, and diagnostic state, including EDC counters, firmware checksum, F32 halt/step/reset, performance counter selection/results, AQL status, interrupt status, and IOV initiator logging.

## Dependencies

This header segment depends on the surrounding generated register-header set:

- Register address-offset macros are not defined here. They are expected to come from the paired GC 10.1.0 register offset headers or other AMDGPU ASIC register headers.
- This file is included directly by AMDGPU/AMDKFD code such as `amdgpu/gfx_v10_0.c`, `amdgpu/sdma_v5_0.c`, `amdgpu/nv.c`, `amdgpu/amdgpu_amdkfd_gfx_v10.c`, `amdgpu/mxgpu_nv.c`, `amdgpu/gfxhub_v2_0.c`, `amdkfd/kfd_packet_manager_v9.c`, `amdkfd/kfd_mqd_manager_v10.c`, and `amdkfd/kfd_device_queue_manager_v10.c`.
- Driver code normally depends on helper macros from AMDGPU register utility headers to apply these field definitions, rather than using the shifts and masks manually everywhere.
- Equivalent or near-equivalent SDMA mask definitions also appear in ASIC-specific headers such as `sdma/sdma_4_4_0_sh_mask.h`, `sdma0/sdma0_4_2_sh_mask.h`, and `sdma1/sdma1_4_2_sh_mask.h`; consumers must include the header matching the active ASIC/IP version.

No Linux kernel symbols, types, or function declarations are introduced by this chunk itself.

## Risks And Invariants

- The chunk boundaries split register definitions. `SDMA0_RLC7_RB_CNTL` begins before line 2604, and `SDMA1_RLC6_IB_CNTL` continues after line 5197. A merged report or any generated documentation must stitch those fields across chunk boundaries.
- Mask/shift pairs are a hardware ABI. A single incorrect bit position can program the wrong hardware field, causing queue hangs, memory faults, interrupt storms, missed interrupts, power-management failures, or invalid DMA behavior.
- Many queue blocks are intentionally repetitive. Mechanical refactoring or deduplication outside the generator would be risky because small per-queue differences can matter, such as `SDMA1_GFX_CONTEXT_CNTL__RESUME_CTX`.
- Address fields encode alignment requirements in their shifts and masks: many low address fields start at bit 2, IB base low fields start at bit 5, and high address fields have either full-width or reduced-width masks. Callers must not treat all address fields as interchangeable 32-bit values.
- VMID and privilege fields in ring and IB controls are security-sensitive in a GPU virtualization and process-isolation context.
- Doorbell, write-pointer polling, and read-pointer writeback fields must remain coherent with queue memory allocation, endian/swap policy, and CPU-visible writeback buffers.
- UTCL1 invalidation, XNACK, page, and physical-address fields are tied to GPUVM behavior. Misdecoding these fields can hide real page faults or invalidate the wrong VMID/range.
- Relaxed-ordering and cache/translation fields affect memory ordering. Incorrect programming can produce subtle data corruption even if queues appear to run.
- Placeholder register comments without field macros, such as `SDMA1_GPU_IOV_VIOLATION_LOG` and several `*_DOORBELL_LOG` comments, indicate named registers whose bit layout is not exposed here. Consumers may still access the whole register through address macros elsewhere.
- Numeric literals use an `L` suffix and are intended as 32-bit register masks. On unusual build configurations, callers should still combine them through the kernel's normal unsigned register helpers to avoid sign-extension or width surprises.

## Unresolved Cross-Chunk References

- The first three `SDMA0_RLC7_RB_CNTL` shift macros and the `RPTR_WRITEBACK_ENABLE` shift are outside the requested range, immediately before line 2604.
- The masks for `SDMA1_RLC6_IB_CNTL`, plus the rest of the RLC6 queue block and later RLC queues if present, are outside this chunk after line 5197.
- Register address definitions, register-instance mappings, and generated comments describing access permissions or reset values are outside this `*_sh_mask.h` line range.
- Actual programming sequences, ordering constraints, delays, polling loops, and reset/hang recovery behavior are in AMDGPU/AMDKFD source files that include this header, not in the header itself.
- The generator or source register database that produced this file is not visible here, so field intent beyond the macro names and bit positions must be confirmed against AMD register specifications or adjacent generated headers.
