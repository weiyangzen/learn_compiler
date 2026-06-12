# Chunk Research: chunk_399047b43c79_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_sh_mask.h`
Line range: 1-2570

## Scope and Structure

This chunk is the first 2,570 lines of a generated AMDGPU ASIC register-field mask header for the SDMA4.4.2.2 `sdma4_sdma4dec` address block. It contains the license, include guard `_sdma4_4_2_2_SH_MASK_HEADER`, one address-block marker, 423 `//SDMA4_*` register comment blocks, and 2,123 preprocessor `#define` constants. There are no C functions, structs, enums, inline helpers, executable statements, or storage definitions in this chunk.

The exported interface is entirely macro-based. Each register field is represented by one or both of:

- `SDMA4_<REGISTER>__<FIELD>__SHIFT`: bit offset for the field.
- `SDMA4_<REGISTER>__<FIELD>_MASK`: bit mask for the field, generally a 32-bit hexadecimal constant with `L` suffix.

These macros are consumed by AMDGPU SDMA register programming code together with companion address/register-offset headers. The header itself does not define register addresses; it only defines bit layout metadata for registers named by other generated headers.

## API Surface

The chunk begins with public SDMA microcode, VM, virtualization, and context-register selector masks:

- `SDMA4_UCODE_ADDR`, `SDMA4_UCODE_DATA`, `SDMA4_VM_CNTL`, `SDMA4_VM_CTX_LO`, `SDMA4_VM_CTX_HI`, `SDMA4_ACTIVE_FCN_ID`, `SDMA4_VM_CTX_CNTL`, `SDMA4_VIRT_RESET_REQ`, and `SDMA4_VF_ENABLE`.
- `SDMA4_CONTEXT_REG_TYPE0` through `SDMA4_CONTEXT_REG_TYPE3`, which encode per-context register presence bits for GFX queue state.
- `SDMA4_PUB_REG_TYPE0` through `SDMA4_PUB_REG_TYPE3`, which encode public register type bitmaps. These include references to public control/status registers, UTCL1 registers, performance counters, IOV violation logs, ULV state, and context selector groups.

Public control and status register field macros cover:

- Power and clock control: `SDMA4_POWER_CNTL`, `SDMA4_CLK_CTRL`, `SDMA4_POWER_CNTL_IDLE`, `SDMA4_ULV_CNTL`.
- Engine control: `SDMA4_CNTL`, `SDMA4_CHICKEN_BITS`, `SDMA4_CHICKEN_BITS_2`, `SDMA4_UNBREAKABLE`.
- Addressing/configuration: `SDMA4_GB_ADDR_CONFIG`, `SDMA4_GB_ADDR_CONFIG_READ`, `SDMA4_MMHUB_CNTL`, `SDMA4_PHYSICAL_ADDR_LO`, `SDMA4_PHYSICAL_ADDR_HI`.
- Status and diagnostics: `SDMA4_STATUS_REG`, `SDMA4_STATUS1_REG`, `SDMA4_STATUS2_REG`, `SDMA4_STATUS3_REG`, `SDMA4_ERROR_LOG`, `SDMA4_GPU_IOV_VIOLATION_LOG`, `SDMA4_GPU_IOV_VIOLATION_LOG2`, `SDMA4_UCODE_CHECKSUM`.
- EDC/ECC and performance monitoring: `SDMA4_EDC_CONFIG`, `SDMA4_EDC_COUNTER`, `SDMA4_EDC_COUNTER_CLEAR`, `SDMA4_PERFMON_CNTL`, `SDMA4_PERFCOUNTER0_RESULT`, `SDMA4_PERFCOUNTER1_RESULT`, `SDMA4_PERFCOUNTER_TAG_DELAY_RANGE`, `SDMA4_F32_COUNTER`.
- Atomic operation control: `SDMA4_ATOMIC_CNTL`, `SDMA4_ATOMIC_PREOP_LO`, `SDMA4_ATOMIC_PREOP_HI`.

The UTCL1-related API surface defines masks for translation/cache behavior and fault/XNACK state:

- `SDMA4_UTCL1_CNTL`, `SDMA4_UTCL1_WATERMK`, `SDMA4_UTCL1_RD_STATUS`, `SDMA4_UTCL1_WR_STATUS`.
- Invalidation registers `SDMA4_UTCL1_INV0`, `SDMA4_UTCL1_INV1`, `SDMA4_UTCL1_INV2`.
- Read/write XNACK address/vector reporting through `SDMA4_UTCL1_RD_XNACK0`, `SDMA4_UTCL1_RD_XNACK1`, `SDMA4_UTCL1_WR_XNACK0`, `SDMA4_UTCL1_WR_XNACK1`.
- Timeout and page status registers `SDMA4_UTCL1_TIMEOUT` and `SDMA4_UTCL1_PAGE`.

The second major API family is queue-context state. The chunk contains full macro sets for the `GFX` and `PAGE` queue contexts, plus repeated RLC context families `RLC0` through most of `RLC5`:

- Ring buffer control/base/pointers: `*_RB_CNTL`, `*_RB_BASE`, `*_RB_BASE_HI`, `*_RB_RPTR`, `*_RB_RPTR_HI`, `*_RB_WPTR`, `*_RB_WPTR_HI`, `*_RB_WPTR_POLL_CNTL`, `*_RB_RPTR_ADDR_HI`, `*_RB_RPTR_ADDR_LO`.
- Indirect buffer state: `*_IB_CNTL`, `*_IB_RPTR`, `*_IB_OFFSET`, `*_IB_BASE_LO`, `*_IB_BASE_HI`, `*_IB_SIZE`, `*_IB_SUB_REMAIN`.
- Scheduling/context state: `*_SKIP_CNTL`, `*_CONTEXT_STATUS`, `*_PREEMPT`, `*_MINOR_PTR_UPDATE`.
- Doorbell/watermark/state reporting: `*_DOORBELL`, `*_STATUS`, `*_DOORBELL_LOG`, `*_WATERMARK`, `*_DOORBELL_OFFSET`.
- Context save area and polling addresses: `*_CSA_ADDR_LO`, `*_CSA_ADDR_HI`, `*_RB_WPTR_POLL_ADDR_HI`, `*_RB_WPTR_POLL_ADDR_LO`.
- AQL and mid-command state: `*_RB_AQL_CNTL`, `*_MIDCMD_DATA0` through `*_MIDCMD_DATA8`, and `*_MIDCMD_CNTL`.

For `GFX`, `PAGE`, and RLC0-RLC4, the queue-context families are complete within this chunk, including their `MIDCMD_CNTL` field masks. For RLC5, the chunk includes `RLC5_RB_CNTL` through `RLC5_MIDCMD_DATA8`, then ends at the `//SDMA4_RLC5_MIDCMD_CNTL` marker without the field macros for that final register.

## Control Flow

There is no runtime control flow. The only preprocessor control flow is the include guard:

- `#ifndef _sdma4_4_2_2_SH_MASK_HEADER`
- `#define _sdma4_4_2_2_SH_MASK_HEADER`

The closing `#endif` is outside this chunk because the full source file continues past line 2570. Include behavior therefore depends on later chunks preserving the guard close.

Consumers use the macros at compile time to construct or extract register fields. Typical downstream control flow is external to this header: call sites read a register, mask and shift fields, or compose a register value by shifting user-chosen field values and applying masks. This header does not enforce value ranges or sequencing.

## State Model

No state is allocated in this chunk. The state represented by the macro names is hardware state in the SDMA engine:

- Microcode address/data and checksum state.
- VM context address/control state and VF/PF virtualization state.
- Public engine control, power, clock, freeze, context-switch, interrupt, and diagnostic state.
- UTCL1 translation, invalidation, fault, XNACK, and waterline state.
- Per-queue ring, indirect-buffer, doorbell, context status, AQL, preemption, and mid-command snapshot state for GFX, PAGE, and RLC queues.

Queue contexts share a repeated layout. `GFX`, `PAGE`, and each `RLCn` family have equivalent bit meanings for ring enable/size, pointer writeback, write-pointer polling, context status, doorbells, IB controls, AQL, and mid-command data/control. This repetition is a useful invariant for consumers that generate per-queue handling, but the macros remain distinct names rather than parametrized definitions.

## Dependencies and Integration Points

This header depends only on the C preprocessor. It does not include other headers in this chunk and has no type dependencies.

Practical integration dependencies are external:

- Register address headers in the same AMDGPU ASIC register tree provide offsets/addresses for the `SDMA4_*` register names; this file only provides bit shifts and masks.
- AMDGPU driver helpers commonly combine `*_MASK` and `*_SHIFT` macros with register read/write helpers such as `RREG32`, `WREG32`, or generated `REG_SET_FIELD`-style macros. Those helpers are not present in this chunk.
- Hardware documentation or the generator source is the authority for field semantics. This chunk exposes symbolic names but not descriptions beyond field names.
- Later chunks of the same file are required for the remaining RLC5 field macros, RLC6/RLC7 queue context macros, and the final include-guard close.

## Risks and Edge Cases

- The constants are generated hardware ABI data. A single incorrect mask or shift can silently program the wrong hardware bit, especially in control registers such as `SDMA4_CNTL`, UTCL1 invalidation/XNACK registers, ring buffer controls, and context status fields.
- Many masks use signed `long` suffix constants such as `0x80000000L` and `0xFFFFFFFFL`. This matches the surrounding generated style, but consumers should treat them as bit patterns and avoid signed arithmetic assumptions on platforms where `long` width or signedness conversions matter.
- The repeated queue-context families invite copy/paste mistakes. The visible repetition suggests intentional structural parity across `GFX`, `PAGE`, and `RLC0`-`RLC5`, but downstream code must not substitute one family prefix for another accidentally because each prefix targets a distinct hardware context/register address.
- Reserved fields are exposed as macros in several selector/status registers. Writing reserved bits can be unsafe unless the hardware programming sequence explicitly requires preserving or setting them.
- Some masks represent multi-bit packed fields that must be range-checked before shifting into place. This header does not provide range validation, so invalid values can overflow into neighboring fields if callers do not mask correctly.
- The chunk boundary splits a register section at `SDMA4_RLC5_MIDCMD_CNTL`. Any per-file synthesis must avoid treating RLC5 mid-command control as absent; its field definitions are expected immediately after this chunk.

## Unresolved Cross-Chunk References

- The include guard is opened in this chunk but not closed in the requested range. The closing `#endif` must be verified in a later chunk.
- `//SDMA4_RLC5_MIDCMD_CNTL` appears at line 2570, but its `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT` shift/mask definitions are outside the range. The equivalent fields are visible for GFX, PAGE, and RLC0-RLC4 and likely continue for RLC5 in the next chunk.
- RLC6 and RLC7 queue-context macro families are not part of this chunk except as future continuation in the same full file; later chunks are needed to confirm whether they match the RLC0-RLC5 pattern.
- The companion register-offset/address file is not in this chunk. Consumers need that file to map these field masks to actual MMIO register numbers.
