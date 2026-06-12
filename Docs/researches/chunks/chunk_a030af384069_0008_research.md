# Chunk Research: chunk_a030af384069_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`  
Line range: 17265-19702

## Scope

This chunk is a generated-style AMD GC 11.0.3 register shift/mask header segment. It contains only preprocessor constants of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`; it defines no functions, structs, enums, storage, or runtime logic. These macros are the bitfield API used by AMDGPU/KFD code to compose, test, or clear 32-bit MMIO register values and MQD image fields.

The range begins mid-register with the trailing masks for `CP_RB0_CNTL` and then covers a large Command Processor block, a smaller Shader Processor Interpolator block, and the beginning of the compute HQD decoder block. The range ends partway through `CP_HQD_DEQUEUE_REQUEST`, before that register's masks appear.

## APIs And Register Groups

The public interface is entirely macro names. Callers combine `*_MASK` and `*__SHIFT` constants with plain C bit operations, often alongside register address macros from `gc_11_0_3_offset.h` and MMIO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, or MQD structure field assignments.

Major API groups in this chunk:

- Ring-buffer and graphics CP queue setup: `CP_RB_CNTL`, `CP_RB_RPTR_WR`, `CP_RB*_RPTR_ADDR`, `CP_RB*_WPTR`, `CP_RB*_BASE_HI`, `CP_RB*_BUFSZ_MASK`, `CP_RB*_ACTIVE`, `CP_RB_STATUS`, and `CP_RB_DOORBELL_*`.
- CP interrupt control/status: global `CP_INT_CNTL`/`CP_INT_STATUS`, ring-specific `CP_INT_CNTL_RING0/1` and `CP_INT_STATUS_RING0/1`, ME pipe interrupt controls/status for ME1/ME2 pipe 0-3, `CPC_INT_CNTL`/`CPC_INT_STATUS`, `CP_ME_F32_INTERRUPT`, `CP_PFP_F32_INTERRUPT`, and `CP_MEC{1,2}_F32_INTERRUPT` plus matching disable masks.
- CP scheduling and priority controls: `CP_ME*_PIPE_PRIORITY_CNTS`, per-pipe priority registers, `CP_RING_PRIORITY_CNTS`, `CP_PROCESS_QUANTUM`, `CP_CONTEXT_CNTL`, `CP_MAX_CONTEXT`, `CP_MAX_DRAW_COUNT`, and IQ wait-time registers.
- CP error, debug, ECC, and UTCL1 reporting: `CP_FATAL_ERROR`, `CP_ECC_FIRSTOCCURRENCE*`, `GB_EDC_MODE`, `CP_DEBUG`, `CP_CPF_DEBUG`, `CP_CPC_DEBUG`, `CPG_UTCL1_*`, `CPC_UTCL1_*`, `CPF_UTCL1_STATUS`, and `CP_HPD_UTCL1_*`.
- Suspend/resume, preemption, and context-save support: `CP_VMID_RESET`, `CP_VMID_PREEMPT`, `CP_VMID_STATUS`, `CPC_SUSPEND_CTX_SAVE_*`, `CP_SUSPEND_RESUME_REQ`, `CP_SUSPEND_CNTL`, and `SPI_COMPUTE_WF_CTX_SAVE`.
- DDID, HPD, and graphics HQD controls: `CPC_DDID_*`, `CP_DDID_*`, `CP_GFX_DDID_*`, `CP_GFX_HPD_*`, `CP_GFX_MQD_*`, and `CP_GFX_HQD_*`.
- DMA watchpoints and trap status: `CP_DMA_WATCH0..3_ADDR_{LO,HI}`, `CP_DMA_WATCH0..3_MASK`, `CP_DMA_WATCH0..3_CNTL`, and `CP_DMA_WATCH_STAT*`.
- Miscellaneous CP control/status: `GC_PRIV_MODE`, `CP_PWR_CNTL`, `CP_PQ_WPTR_POLL_CNTL*`, jump-table status, busy hysteresis registers, soft reset, SDMA crossbar/handshake fields, timestamp offsets, and CP soft-disable/reset controls.
- Address block transition at line 19387 into `gc_spipdec`: `SPI_ARB_PRIORITY`, `SPI_ARB_CYCLES_0/1`, `SPI_WCL_PIPE_PERCENT_*`, `SPI_USER_ACCUM_VMID_CNTL`, `SPI_GDBG_PER_VMID_CNTL`, `SPI_COMPUTE_QUEUE_RESET`, and `SPI_COMPUTE_WF_CTX_SAVE`.
- Address block transition at line 19483 into `gc_cpphqddec`: `CP_HPD_UTCL1_*`, `CP_MQD_BASE_ADDR*`, `CP_HQD_ACTIVE`, `CP_HQD_VMID`, `CP_HQD_PERSISTENT_STATE`, `CP_HQD_*_PRIORITY`, `CP_HQD_QUANTUM`, `CP_HQD_PQ_*`, `CP_HQD_IB_*`, `CP_HQD_IQ_TIMER`, `CP_HQD_IQ_RPTR`, and the first four `CP_HQD_DEQUEUE_REQUEST` shift macros.

## Control Flow

There is no executable control flow in this chunk. The effective control flow is in downstream driver code that reads a register or MQD field, masks out a bit range, shifts in a new encoded value, and writes the result back. The macros in this chunk therefore influence control flow indirectly by defining which hardware bits enable interrupts, queue execution, doorbells, preemption, dequeue requests, soft reset, suspend/resume, debug traps, and fault reporting.

Representative downstream patterns visible in the tree include KFD MQD managers using `CP_HQD_PQ_CONTROL__RPTR_BLOCK_SIZE__SHIFT`, `CP_HQD_PQ_CONTROL__NO_UPDATE_RPTR_MASK`, `CP_HQD_PQ_CONTROL__SLOT_BASED_WPTR__SHIFT`, `CP_HQD_PQ_CONTROL__QUEUE_FULL_EN__SHIFT`, `CP_HQD_PQ_CONTROL__PRIV_STATE__SHIFT`, and `CP_HQD_PQ_CONTROL__KMD_QUEUE__SHIFT` to construct queue descriptors. AMDGPU graphics code also references HQD and CP interrupt registers through offset macros and MMIO accessors. This header does not decide when those operations happen.

## State Modeled

The macros describe hardware-visible state rather than C state:

- Queue/ring state: ring buffer size/block size, read/write pointers, report addresses, queue VMID/VQID, active/busy flags, execution enable/disable bits, queue fullness/empty status, and kernel/non-privileged queue attributes.
- Doorbell state: doorbell offsets, enable/hit/clear bits, scheduler hit/source bits, lower/upper doorbell ranges, and per-queue or master clear controls.
- Interrupt state: enable and status bits for resume/suspend, DMA watch, VM doorbell writes, ECC, GPF, polling timeouts, busy/empty/idle transitions, privilege/opcode errors, timestamp, reserved-bit errors, generic interrupts, EOP/TCL1/F32 interrupts, and CPC queue/cmp/UTCL1 events.
- VM and security state: VMID mappings, VMID reset/preempt/status, TMZ-related fields, privilege state, memory-controller privilege mode, and debug/trap per-VMID controls.
- Error/debug state: fatal error latches, ECC first occurrence metadata, UTCL1 fault/retry/PRT reporting, DMA watchpoint metadata, debug mux/control fields, jump-table loaded/write-mask status, and busy hysteresis counters.
- Scheduling/preemption state: priority counters, pipe/ring priorities, processing quantum, wait timers, compute context save/suspend controls, queue relaunch/restore/switch-QoS fields, and HPD/HQD dequeue/timer controls.
- Address-bearing state: multiple low/high base or report addresses with low-bit alignment encoded in the masks, such as `*_ADDR` fields shifted by 2 or 3 bits and high fields commonly masked to 16 bits.

## Dependencies

This chunk depends on consumers knowing the corresponding register addresses and access mechanisms. The address definitions are not in this file segment; they are supplied by sibling offset/default headers such as `gc_11_0_3_offset.h` and by SOC15 register access helpers elsewhere in AMDGPU.

It also depends on local naming conventions generated across ASIC families. The same macro names are reused by multiple `gfx_v*` and `kfd_mqd_manager_v*` implementations, so the exact field layout selected at compile time is controlled by which ASIC-specific header is included. For GC 11.0.3 users, direct includes were visible in files such as `amdgpu/gfx_v11_0_3.c`, `amdgpu/gfxhub_v3_0_3.c`, and `amdgpu/imu_v11_0_3.c`.

The `CP_HQD_PQ_CONTROL` and related HQD macros are especially coupled to MQD layouts and queue management code. Consumers write them into MQD memory images as well as hardware registers; incorrect shifts or masks would affect both programmed descriptors and direct register access.

## Risks And Edge Cases

- Boundary truncation: line 17265 starts after the `CP_RB0_CNTL` shift definitions and earlier masks, so this chunk alone cannot fully document `CP_RB0_CNTL`. Line 19702 ends before the `CP_HQD_DEQUEUE_REQUEST` masks, leaving that register incomplete here.
- Address alignment assumptions are encoded in masks and shifts. Fields such as `*_RPTR_ADDR`, `*_BASE_ADDR`, and `*_WPTR_POLL_ADDR` omit low bits; callers must pass appropriately aligned addresses before shifting/masking.
- Wide all-bit masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on normal unsigned 32-bit register handling by callers. Misusing them with signed arithmetic could produce incorrect comparisons or warnings.
- Some registers are write-control or status-latch oriented, such as interrupt status, doorbell clear, soft reset, suspend, DMA watch status, and dequeue request fields. The header does not encode read/clear/write-one semantics; consumers need hardware documentation or established driver patterns.
- Cross-family macro reuse can hide layout drift. Similar names exist for older GFX/GC generations, but fields such as TMZ, QoS, tunnel dispatch, and HPD/HQD controls are generation-sensitive.
- Several fields are reserved-like or opaque (`RSVD*`, generic interrupts, debug muxes, CAM data, DDID controls). This chunk provides bit positions but no semantic contract beyond names.

## Unresolved Cross-Chunk References

- `CP_RB0_CNTL` is split across the previous chunk and this chunk. This chunk includes masks from `MIN_AVAILSZ_MASK` through `RB_RPTR_WR_ENA_MASK` but not the register comment or shift definitions.
- The base address block before `gc_spipdec` likely starts before line 17265. The chunk contains many CP register fields but not the address-block header naming that region.
- `CP_HQD_DEQUEUE_REQUEST` continues after line 19702. This chunk includes only `DEQUEUE_REQ`, `IQ_REQ_PEND`, `DEQUEUE_INT`, and `IQ_REQ_PEND_EN` shift definitions; its masks and any later fields must be resolved from the next chunk.
- The actual numeric `mm*` register offsets, default reset values, and register access helper definitions are outside this chunk.
- Hardware meaning for many encoded values, such as priority levels, cache policies, quantum scales, retry/interrupt types, and debug mux selections, is not derivable from this mask header alone.
