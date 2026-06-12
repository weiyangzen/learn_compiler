# Chunk Research: chunk_4ab5274126f3_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 4999-7590

## Scope

This chunk is a generated-style C preprocessor register field header for AMD GC 12.1.0 SDMA1 registers. It contains only `#define` constants and register-name comments; there are no functions, structs, variables, or executable statements.

The range starts in the middle of `SDMA1_SDMA_QUEUE0_RB_CNTL`: lines 4984-4998, outside this chunk, contain the register comment, the `__SHIFT` definitions, and the first masks. Line 4999 begins with the `RB_SWAP_ENABLE_MASK`. The range ends in the middle of `SDMA1_SDMA_PUB_REG_TYPE1`: line 7590 is the `SDMA_UTCL1_TIMEOUT__SHIFT`, while the remaining shifts and all masks for this register continue at lines 7591-7624.

The complete material visible in this chunk covers:

- The tail of queue 0 ring-buffer control masks, then queue 0 register field masks/shifts from `RB_BASE` through `DUMMY_REG2`.
- Full repeated `SDMA1_SDMA_QUEUE1` through `SDMA1_SDMA_QUEUE9` field definitions.
- The start of the `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmahypdec:1` address block at line 7406.
- SDMA1 virtualization/context control fields: `VM_CTX_LO`, `VM_CTX_HI`, `ACTIVE_FCN_ID`, `VM_CTX_CNTL`, and `VIRT_RESET_REQ`.
- Context/public register classification masks: `CONTEXT_REG_TYPE0`, `CONTEXT_REG_TYPE1`, `CONTEXT_REG_TYPE2`, `PUB_REG_TYPE0`, and the first part of `PUB_REG_TYPE1`.

## APIs And Data Model

The public API provided by this chunk is a set of macro constants named as:

- `SDMA1_<register>__<field>__SHIFT`
- `SDMA1_<register>__<field>_MASK`

Consumers combine the shift constants and masks with register reads/writes, commonly alongside matching address macros from `gc_12_1_0_offset.h`. For example, the offset header defines `regSDMA1_SDMA_QUEUE0_RB_CNTL` and `regSDMA1_SDMA_PUB_REG_TYPE1`, while this header defines the bit layout inside those registers.

The per-queue register layout is repeated for queue indices 0 through 9. For each complete queue in this chunk, the register families include:

- Ring-buffer control and addressing: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_LO`, `RB_RPTR_ADDR_HI`, `RB_WPTR_POLL_ADDR_LO`, and `RB_WPTR_POLL_ADDR_HI`.
- Indirect-buffer controls and pointers: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Queue notification and scheduling: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `SCHEDULE_CNTL`, and `PREEMPT`.
- Context and MQD-related state: `CSA_ADDR_LO`, `CSA_ADDR_HI`, `MQD_BASE_ADDR_LO`, `MQD_BASE_ADDR_HI`, `MQD_CONTROL`, `CONTEXT_SWITCH_STATUS`, and `CONTEXT_STATUS`.
- AQL/mid-command/debug counters: `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, `MIDCMD_CNTL`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, `UTILIZATION_LO`, `UTILIZATION_HI`, `WAIT_UNSATISFIED_THD`, `DUMMY_REG`, `DUMMY_REG1`, and `DUMMY_REG2`.

Representative field meanings visible in the queue macros include enable bits, queue size, poll/writeback/swap controls, VMID and privilege fields, address/offset fields, AQL packet sizing, preemption controls, doorbell capture/error bits, context-switch exception bits, utilization counters, MQD base address fields, and context-status bits such as selected/idle/expired/exception/preempt-disable/write-pointer-pending.

The hypdec block adds virtualization and register-classification macros:

- `SDMA1_SDMA_VM_CTX_LO` and `_HI` expose address fields.
- `SDMA1_SDMA_ACTIVE_FCN_ID` exposes `VFID`, `VF`, and reserved bits.
- `SDMA1_SDMA_VM_CTX_CNTL` exposes privilege, VMID, memory physical/type, and busy-status-report enable fields.
- `SDMA1_SDMA_VIRT_RESET_REQ` exposes VF and PF reset request bits.
- `SDMA1_SDMA_CONTEXT_REG_TYPE0/1/2` and `SDMA1_SDMA_PUB_REG_TYPE0/1` define bitmap classifications for context or public SDMA registers.

## Control Flow

There is no control flow in this chunk. The header is consumed by C compilation as textual macro definitions.

Runtime control flow appears only in users that include this header, such as `amdgpu/sdma_v7_1.c`, `amdgpu/gfx_v12_1.c`, `amdgpu/mes_v12_1.c`, `amdkfd/kfd_mqd_manager_v12_1.c`, and related GC 12.1.0 AMDGPU/KFD files. Those users decide when to read, write, mask, shift, or compare SDMA registers. This chunk only supplies the numeric bit positions and masks those flows rely on.

## State

No software state is declared or mutated here. The macros describe hardware state fields in SDMA1 registers:

- Queue state: ring-buffer base/read/write pointers, indirect-buffer pointers, MQD base/control, doorbell state, context status, context-switch exceptions, preemption state, and utilization counters.
- Fault/status state: VM holes, page exceptions, command timeout, queue hang, doorbell errors, SRAM/DRAM ECC, and write-pointer/read-pointer ordering exceptions in `CONTEXT_SWITCH_STATUS`.
- Virtualization state: active VF identity, VM context address/control, VF/PF reset request bits, and register-type bitmap metadata.

Because these are constants, the real mutable state lives in GPU registers and firmware-managed queues, not in this header.

## Dependencies

This chunk depends on the generated naming contract shared across AMDGPU register headers:

- `gc_12_1_0_offset.h` supplies register addresses and base-index macros corresponding to these field masks.
- Driver code includes `gc_12_1_0_sh_mask.h` to construct bitfield values for MMIO/register access.
- Existing AMDGPU helper macros outside this chunk typically combine `*_MASK` and `*_SHIFT` values to prepare fields or decode register values.
- The queue macros are part of the larger SDMA1 section; queue 0 begins before this range, and public-register metadata continues after it.

The file itself has no `#include` directives or local type dependencies in this range.

## Risks

The main risk is generated data integrity. A wrong mask or shift compiles cleanly but can cause incorrect SDMA queue programming, broken doorbell handling, invalid VMID/privilege setup, bad pointer writeback, incorrect preemption, or misreported fault/status bits.

The repeated queue layout increases copy/generation risk. Queues 1-9 are structurally identical in this range, so a one-off mismatch in a single queue may be hard to spot by review. Queue 0 is also split by the chunk boundary, so validating its `RB_CNTL` field set requires lines 4984-5006, not this chunk alone.

Address and offset fields frequently use alignment masks such as `0xFFFFFFFCL` with shift `0x2`, while high address registers often use full-width or 24-bit masks. Consumers must not treat all address halves uniformly.

`CONTEXT_STATUS__EXCEPTION_MASK` spans bits 4-6 while the visible shift is `0x4`; consumers need to preserve the multi-bit nature of that field. Similarly, packed bitmap registers such as `CONTEXT_REG_TYPE0/1` and `PUB_REG_TYPE0/1` are classifications of other registers, not queue control registers themselves.

The line range ends before the `SDMA1_SDMA_PUB_REG_TYPE1` masks. Any analysis limited to this chunk cannot fully validate the `PUB_REG_TYPE1` field/mask pairs.

## Unresolved Cross-Chunk References

- `SDMA1_SDMA_QUEUE0_RB_CNTL` begins at line 4984; this chunk only includes masks from `RB_SWAP_ENABLE_MASK` through `RB_VMID_MASK`.
- The preceding SDMA1 public/control/RAS/memhub definitions are outside this chunk and provide immediate context for the queue block.
- `SDMA1_SDMA_PUB_REG_TYPE1` continues at lines 7591-7624 with additional shift definitions and all mask definitions.
- Later `SDMA1_SDMA_PUB_REG_TYPE2` and following public register classification definitions are outside this chunk.
- Matching register address macros live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`.
- Actual read/write behavior is in AMDGPU/KFD consumers such as `sdma_v7_1.c`, `gfx_v12_1.c`, `mes_v12_1.c`, and `kfd_mqd_manager_v12_1.c`, outside this chunk.
