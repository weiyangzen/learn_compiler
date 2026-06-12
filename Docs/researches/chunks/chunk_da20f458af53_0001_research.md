# Chunk Research: chunk_da20f458af53_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`  
Line range: 1-2532

## Scope and Role

This chunk is the opening slice of AMD's generated GC 12.1.0 register shift/mask header. It contains the license, include guard, and 2,103 `#define` constants for the `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmadec` address block. The visible register definitions are almost entirely for `SDMA0_SDMA_*`: SDMA decode/start state, global engine control/status, UTCL1/TLB/cache/invalidation/error state, RAS/poison/memhub controls, and repeated queue register fields.

The chunk covers all field shift/mask pairs for SDMA queues 0 through 5, then begins queue 6. It ends inside `SDMA0_SDMA_QUEUE6_SCHEDULE_CNTL`: the shift constants for `GLOBAL_ID`, `PROCESS_ID`, `LOCAL_ID`, and `CONTEXT_QUANTUM` are visible, but the matching mask constants start at line 2533 and are outside this requested range.

## APIs and Macro Surface

- Header API: `_gc_12_1_0_SH_MASK_HEADER` include guard protects a generated C preprocessor namespace of register field constants.
- Naming convention: each field is exposed as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. These constants are designed for AMD register helpers such as `REG_SET_FIELD(value, REGISTER, FIELD, field_value)` and `REG_GET_FIELD(value, REGISTER, FIELD)`, and for direct bit composition with shifts and masks.
- Common SDMA engine macros cover:
  - microcontroller/decode state: `SDMA0_SDMA_DEC_START`, `SDMA0_SDMA_MCU_MISC_CNTL`, `SDMA0_SDMA_UCODE_REV`, and global timestamp registers;
  - engine controls: `SDMA0_SDMA_POWER_CNTL`, `SDMA0_SDMA_CNTL`, `SDMA0_SDMA_CNTL1`, freeze/watchdog/process/global quantum, cache/DCC/HBM page, atomic control, and clock gating controls;
  - engine status: `SDMA0_SDMA_STATUS_REG`, `STATUS1_REG` through `STATUS8_REG`, queue status bitmaps, interrupt status, AQL status, invalid address source/logs, GPU IOV violation logs, RAS status, poison info, and scratch/timestamp registers;
  - UTCL1 and translation state: warmup, page, timeout, watermarks, read/write status, invalidation registers, and read/write XNACK state.
- Queue macros for queues 0-5 are complete and repeated with identical shape:
  - ring-buffer setup: `QUEUE<n>_RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_LO`, and `RB_RPTR_ADDR_HI`;
  - indirect-buffer setup: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`;
  - doorbell and context-save setup: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, and `CSA_ADDR_HI`;
  - scheduling and queue mode: `SCHEDULE_CNTL`, `PREEMPT`, `RB_WPTR_POLL_ADDR_LO/HI`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, `MQD_BASE_ADDR_LO/HI`, and `MQD_CONTROL`;
  - diagnostics and accounting: `CONTEXT_SWITCH_STATUS`, `MIDCMD_CNTL`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, `UTILIZATION_LO/HI`, `WAIT_UNSATISFIED_THD`, `CONTEXT_STATUS`, and dummy registers.
- Queue 6 is partially visible through `RB_CNTL`, base/pointer registers, IB registers, doorbell registers, CSA address registers, and the shift half of `SCHEDULE_CNTL`.

## Control Flow

This header has no executable control flow, functions, conditionals, or data structures beyond preprocessor definitions. Runtime control flow is created in consuming driver code that reads/writes GC registers and uses these constants to pack or unpack fields.

The implied usage flow in consumers is:

1. Include this header together with `gc_12_1_0_offset.h`, which supplies the corresponding `regSDMA0_*` register offsets.
2. Read a register with AMDGPU MMIO helpers such as `RREG32_SOC15_IP`.
3. Modify fields with `REG_SET_FIELD` or direct `value << REGISTER__FIELD__SHIFT` composition.
4. Write the result back with `WREG32_SOC15_IP`, or decode status with `REG_GET_FIELD` and `*_MASK` constants.

Visible external examples include `sdma_v7_1.c`, which uses `SDMA0_SDMA_QUEUE0_RB_CNTL` fields to enable/disable rings, size ring buffers, configure pointer writeback and doorbells, and check `SDMA0_SDMA_STATUS_REG__IDLE_MASK` / `UCODE_INIT_DONE`. KFD MQD code uses queue 0 SDMA field shifts to initialize SDMA MQDs and doorbell offsets.

## State and Invariants

- The file encodes hardware register layout, not software-owned state. Correctness depends on every `SHIFT` and `MASK` matching the GC 12.1.0 hardware specification and the paired register offsets in `gc_12_1_0_offset.h`.
- Most address fields are aligned by construction: many low address macros start at shift `0x2` and mask with `0xFFFFFFFC` or `0x0FFFFFFC`, reflecting 4-byte-aligned pointer/register encodings. `RB_BASE` stores lower base bits differently from pointer-address fields; consumers must follow each field's own shift/mask instead of assuming one address convention.
- Queue register groups are intended to be layout-identical across queue numbers. Consumers often compute offsets from queue 0 using offset strides while reusing queue 0 field names, so queue 0 field definitions are especially important even when programming queues beyond 0.
- Full-width data/status registers use `0xFFFFFFFFL` masks and shift zero. Multi-bit fields such as `RB_SIZE`, `RB_VMID`, `CMD_VMID`, `CONTEXT_QUANTUM`, and exception/status aggregates require masking to avoid corrupting neighboring fields.
- Reserved fields are represented as ordinary mask/shift macros in several registers. They document occupied bit ranges but should generally not be set by new code unless hardware documentation requires it.

## Dependencies

- Direct companion dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h` provides the register addresses and base indexes for the same `SDMA0_SDMA_*` names.
- Primary include users in this tree include `amdgpu/sdma_v7_1.c`, `amdgpu/gfx_v12_1.c`, `amdgpu/mes_v12_1.c`, `amdgpu/amdgpu_amdkfd_gfx_v12_1.c`, `amdgpu/gfxhub_v12_1.c`, `amdgpu/imu_v12_1.c`, `amdgpu/soc_v1_0.c`, `amdkfd/kfd_mqd_manager_v12_1.c`, and `amdkfd/kfd_device_queue_manager_v12_1.c`.
- The macros depend on AMDGPU register helper conventions from the broader driver: `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32*`, `WREG32*`, `SOC15_REG_ENTRY*`, and SDMA register-offset helper code.
- KFD SDMA MQD initialization depends on these queue field definitions matching `struct v12_sdma_mqd` layout and firmware/hardware expectations for RB, IB, doorbell, AQL, preemption, and MQD base fields.
- This chunk is one slice of a much larger generated header. Later lines define additional queue 6 fields, remaining queues, and other GC register block masks used by the same include users.

## Risks and Fragile Points

- A bad shift or mask silently programs the wrong hardware bits. For SDMA queue fields, that can corrupt ring base/pointer state, enable/disable the wrong queue behavior, break pointer writeback, misroute doorbells, or create VMID/privilege mistakes.
- Address fields are particularly sensitive. Several fields drop low alignment bits through shift `0x2`, while others are full-width or only 24 bits high. Treating all SDMA addresses as the same encoding can truncate or misalign GPU addresses.
- Queue 0 definitions have broader blast radius than their names suggest. Driver code commonly uses queue 0 register fields while programming queue instances by offset arithmetic, so a queue 0 field bug can affect all SDMA queue programming.
- Status and exception masks are used by reset, hang detection, interrupt, debug, and RAS paths. Mislabeling bits such as `IDLE`, `UCODE_INIT_DONE`, page/VM exceptions, ECC exceptions, or poison status can cause false readiness, missed faults, or incorrect recovery decisions.
- The generated suffix `L` on masks assumes normal Linux C integer behavior. Full-width masks such as `0xFFFFFFFFL` must be handled carefully in expressions where signedness or width could matter, especially outside normal kernel `u32` usage.
- This chunk is incomplete at its end. Any analysis or code generation based only on lines 1-2532 would see queue 6 `SCHEDULE_CNTL` shifts without their masks and would miss the rest of the queue 6 register group.

## Unresolved Cross-Chunk References

- Line 2533 continues `SDMA0_SDMA_QUEUE6_SCHEDULE_CNTL` with the missing mask constants. The following lines also define queue 6 `IB_SUB_REMAIN`, `PREEMPT`, dummy, write-pointer-poll, AQL, minor pointer update, context switch, mid-command, utilization, MQD, and context status fields.
- Later chunks are required to document queues beyond queue 6, any SDMA1 mirrored definitions, and non-SDMA GC register masks in this same `gc_12_1_0_sh_mask.h` file.
- Register offsets, base indexes, and queue spacing are not defined in this chunk; they must be cross-referenced with `gc_12_1_0_offset.h` and consumers such as `amdgpu_amdkfd_gfx_v12_1.c` and `sdma_v7_1.c`.
- Higher-level meanings of field values are not encoded here. For example, legal encodings for `RB_SIZE`, `RPTR_WRITEBACK_TIMER`, cache temporal hints/scopes, AQL packet sizing, response modes, and exception codes require hardware documentation or consuming driver logic.
- The visible include users also rely on non-SDMA field families from later regions of this same generated header, such as `SH_MEM_*`, CP/HQD/MQD fields, MES, GFX, VM hub, and other GC masks; those are outside this requested chunk.
