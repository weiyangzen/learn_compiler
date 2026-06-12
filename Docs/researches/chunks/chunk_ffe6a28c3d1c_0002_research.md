# Chunk Research: chunk_ffe6a28c3d1c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma7/sdma7_4_2_2_sh_mask.h`
Line range: 2571-2956

## Scope

This chunk is the final region of a generated AMD SDMA7 register shift/mask header. It contains only preprocessor constants and one closing `#endif`; there are no functions, structs, enums, executable statements, or runtime initialization paths.

The line range starts inside the `SDMA7_RLC5_MIDCMD_CNTL` register block, providing only that register's field shifts and masks. It then covers complete and mechanically parallel field definitions for the `SDMA7_RLC6_*` and `SDMA7_RLC7_*` RLC queue/register contexts. The range ends at the file's closing include-guard `#endif`.

Within the requested range there are 300 `#define` entries: 150 `__SHIFT` constants and 150 `_MASK` constants. The visible register-comment blocks include 42 RLC6 registers and 42 RLC7 registers, plus the partial RLC5 mid-command control block at the start.

## APIs And Exported Surface

The exported surface is a C preprocessor macro namespace for bitfield packing and extraction. Each visible field is represented by:

- `SDMA7_<context>_<register>__<field>__SHIFT`, the bit offset.
- `SDMA7_<context>_<register>__<field>_MASK`, the register-width mask.

The partial `SDMA7_RLC5_MIDCMD_CNTL` block exposes `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.

The complete `SDMA7_RLC6_*` and `SDMA7_RLC7_*` blocks expose the same register-field families for two RLC contexts:

- Ring-buffer setup and pointers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`.
- Write-pointer polling and writeback address state: `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_HI`, `RB_WPTR_POLL_ADDR_LO`.
- Indirect-buffer state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `IB_SUB_REMAIN`.
- Scheduling and context state: `SKIP_CNTL`, `CONTEXT_STATUS`, `PREEMPT`, `MINOR_PTR_UPDATE`.
- Doorbell and queue status: `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `DOORBELL_OFFSET`.
- Memory/context-save and tuning state: `WATERMARK`, `CSA_ADDR_LO`, `CSA_ADDR_HI`, `DUMMY_REG`, `RB_AQL_CNTL`.
- Mid-command capture/control registers: `MIDCMD_DATA0` through `MIDCMD_DATA8`, plus `MIDCMD_CNTL`.

This file supplies only field layout macros. The companion address macros are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma7/sdma7_4_2_2_offset.h`, where the corresponding `mmSDMA7_RLC6_*` and `mmSDMA7_RLC7_*` register offsets are defined.

## Control Flow

There is no runtime control flow in this chunk. The declaration order is the hardware register order:

1. Finish the already-started `SDMA7_RLC5_MIDCMD_CNTL` field definitions.
2. Define all visible `SDMA7_RLC6_*` field shifts and masks, from `RB_CNTL` through `MIDCMD_CNTL`.
3. Repeat the same field pattern for `SDMA7_RLC7_*`.
4. Close the header guard with `#endif`.

Runtime behavior is supplied by consumers elsewhere in the AMDGPU driver that include this header and use the constants with register read, write, field extraction, and read-modify-write helpers.

## State And Data Model

The chunk models hardware register state indirectly. It does not allocate software state or mutate data by itself.

The represented state domains are SDMA ring and execution context state:

- Ring-buffer enablement, size, byte swapping, privilege, VMID, and read-pointer writeback controls in `RB_CNTL`.
- 32-bit and high-word address/pointer fields for ring base, read pointer, write pointer, polling addresses, context-save area, and indirect-buffer base.
- Doorbell enable/capture bits, doorbell offset, backend error logging, and write-pointer update status.
- Indirect-buffer enablement, swap mode, VMID, base, offset, read pointer, size, and remaining sub-IB size.
- Context lifecycle bits including selected, idle, expired, exception, context-switch eligibility/readiness, preempted, and preempt-disable.
- Watermark fields for read and write outstanding limits.
- AQL packet configuration fields and minor pointer update enablement.
- Mid-command data capture registers with full 32-bit data fields and a control register for validity, copy mode, split state, and preemption allowance.

Most address-like low registers mask off alignment bits: for example `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_LO`, `CSA_ADDR_LO`, and `DOORBELL_OFFSET` begin at bit 2, while `IB_BASE_LO` begins at bit 5. Consumers must preserve these alignment assumptions when composing hardware addresses.

## Dependencies

This chunk depends on broader generated-header context:

- The include guard, license/comment prologue, and earlier SDMA7 register families are outside the requested range.
- Register address constants are not present here; consumers need `sdma7_4_2_2_offset.h` for `mmSDMA7_RLC6_*`, `mmSDMA7_RLC7_*`, and the partial `mmSDMA7_RLC5_MIDCMD_CNTL` address macros.
- The macros are intended for AMDGPU SDMA code using standard register access helpers and field helpers, but no helper names are referenced directly in this chunk.
- Hardware semantics such as read-only status, write-one-to-clear behavior, firmware ownership, and reset values must come from SDMA7 hardware documentation or from the driver code that uses these macros.

There are no local includes, types, functions, or C symbols referenced by this slice.

## Risks And Review Notes

- This is generated hardware metadata. Manual changes are high risk because a wrong mask or shift can program the wrong SDMA queue field, corrupt pointer/address setup, mis-handle doorbells, or misread preemption/context status.
- RLC6 and RLC7 are mechanically parallel. Pattern drift between corresponding `SDMA7_RLC6_*` and `SDMA7_RLC7_*` definitions would be suspicious, except for their external register offsets in the companion offset header.
- Pointer and address masks encode alignment. Treating low-address fields as raw 32-bit values would lose the reserved low bits and may produce invalid queue, writeback, polling, context-save, or IB addresses.
- `RB_CNTL`, `IB_CNTL`, `DOORBELL`, `PREEMPT`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, and `MIDCMD_CNTL` contain operational control bits, not just passive status fields. Incorrect use can enable queues, change VMID attribution, affect preemption, or alter command processing behavior.
- `CONTEXT_STATUS`, `STATUS`, and `DOORBELL_LOG` look like status/logging registers, but this chunk does not reveal whether any bits are sticky, clear-on-read, or write-one-to-clear.
- Masks use an `L` suffix. Consumers should use appropriately unsigned register-width types when shifting/composing values to avoid signedness surprises.

## Unresolved Cross-Chunk References

- Previous chunk: contains the `//SDMA7_RLC5_MIDCMD_CNTL` comment and prior `SDMA7_RLC5_*` mid-command data definitions immediately before line 2571; this chunk starts with the RLC5 control field macros but not the full RLC5 section.
- Earlier file context: contains the header guard, file prologue, and SDMA7/RLC0-RLC5 register field definitions outside this line range.
- Companion offset header: `sdma7_4_2_2_offset.h` supplies the `mmSDMA7_RLC5_MIDCMD_CNTL`, `mmSDMA7_RLC6_*`, and `mmSDMA7_RLC7_*` addresses/base-index macros needed to pair these masks with actual registers.
- External AMDGPU users: driver source files must be inspected to determine which of these fields are written during SDMA queue setup, which are read for diagnostics, and which are firmware-owned.
