# Chunk Research: chunk_0a0a3034af9d_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_sh_mask.h`  
Line range: 2531-3300

## Scope

This chunk is the final slice of a generated AMD SDMA 4.4.2 shift/mask header. It contains C preprocessor constants and register grouping comments only: 593 `#define` lines in the requested range, split into 296 `__SHIFT` constants and 297 `_MASK` constants, plus the closing `#endif` at line 3300. There are no functions, structs, enums, executable statements, storage objects, direct MMIO accesses, loops, branches, locks, or local include directives.

The range starts in the middle of `SDMA_RLC4_RB_CNTL`: only the final `SDMA_RLC4_RB_CNTL__RB_VMID_MASK` definition is visible at line 2531. It then finishes the rest of the `SDMA_RLC4` queue-context field metadata, defines complete repeated queue-context schemas for `SDMA_RLC5`, `SDMA_RLC6`, and `SDMA_RLC7`, and closes the header guard.

## Exported APIs and Macro Families

The exported API is the macro namespace. Driver code includes this header and uses the field constants with matching SDMA 4.4.2 register address macros from companion headers.

- `REGISTER__FIELD__SHIFT` macros define the low bit position of a hardware register field.
- `REGISTER__FIELD_MASK` macros define the already-positioned mask for that field.
- The visible register families are `SDMA_RLC4_*`, `SDMA_RLC5_*`, `SDMA_RLC6_*`, and `SDMA_RLC7_*`.
- `SDMA_RLC4_*` is partial at the start: the chunk has only the final `RB_CNTL` mask, then all subsequent visible RLC4 registers from `RB_BASE` through `MIDCMD_CNTL`.
- `SDMA_RLC5_*`, `SDMA_RLC6_*`, and `SDMA_RLC7_*` are complete within this range from each `RB_CNTL` comment through each `MIDCMD_CNTL` mask block.

Each complete RLC queue family exposes the same register-field pattern:

- Ring buffer control: `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, read-pointer writeback enable/swap/timer, `RB_PRIV`, and `RB_VMID`.
- Ring buffer addresses and pointers: `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, and `RB_WPTR_HI`.
- Write-pointer polling: `RB_WPTR_POLL_CNTL`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`.
- Read-pointer writeback address: `RB_RPTR_ADDR_HI` and `RB_RPTR_ADDR_LO`, including `RPTR_WB_IDLE`.
- Indirect buffer controls: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, and `IB_SIZE`.
- Queue execution state: `SKIP_CNTL`, `CONTEXT_STATUS`, `PREEMPT`, `IB_SUB_REMAIN`, `DUMMY_REG`, `MINOR_PTR_UPDATE`, and `RB_AQL_CNTL`.
- Host signaling and diagnostics: `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, and `DOORBELL_OFFSET`.
- Context-save and mid-command state: `CSA_ADDR_LO`, `CSA_ADDR_HI`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, and `MIDCMD_CNTL`.

## Control Flow and Programming Model

This chunk has no local control flow. The runtime programming model is implied by the register fields and is implemented by AMDGPU SDMA code outside this header:

1. Driver code selects one SDMA RLC queue instance, such as RLC5, RLC6, or RLC7.
2. Register helper macros or inline functions combine a companion register offset with these shift and mask constants.
3. Writers compose bitfields for queue setup, pointer polling, doorbells, AQL, preemption, or mid-command restore state.
4. Readers extract status fields such as idle, exception, context-switch readiness, write-pointer update state, doorbell capture, or watermark counters.

The repeated schema implies the normal queue lifecycle: configure ring base/size and VMID, configure read-pointer writeback and write-pointer polling, configure IB and AQL behavior, enable doorbell signaling, observe context status, and use preemption/mid-command fields when context switching or recovering in-flight SDMA work. The header does not encode ordering, required waits, timeout policy, reset sequencing, interrupt handling, or locking.

## State Represented

The macros describe hardware register layout, not software-owned state. The visible hardware state categories include:

- Queue ring state: base address, high address bits, read/write pointers, ring size, swapping, privilege, VMID, and read-pointer writeback cadence.
- Host queue update state: doorbell enable/captured flags, doorbell offset, write-pointer poll address/control, write-pointer update pending/fail count, and doorbell log data.
- Indirect buffer state: enable/swap, switch-inside-IB behavior, command VMID, IB privilege, base address, read pointer, offset, size, and remaining sub-IB size.
- Context switch and preemption state: selected, idle, expired, exception, context-switchable, context-switch-ready, preempted, preempt-disable, and IB preempt request bits.
- Memory/address state: context-save-area low/high addresses, write-pointer poll address, read-pointer writeback address, and alignment-masked address fields.
- Flow-control and packet state: skip count, AQL enable/packet size/packet step, minor pointer update enable, and mid-command data/control registers used for command splitting or preemption restore.
- Watermark and outstanding work state: read and write outstanding counters exposed through `WATERMARK`.

Full 32-bit masks such as `0xFFFFFFFFL` are used for many pointer/data registers. Address-low masks such as `0xFFFFFFFCL` and `0xFFFFFFE0L` show that low address bits are reserved for alignment or status and must not be populated as address payload by consumers.

## Dependencies and Consumers

This chunk depends on the surrounding generated header for the opening include guard, provenance, and earlier SDMA field definitions. The `#endif` at line 3300 closes that guard, but the corresponding `#ifndef`/`#define` is outside this range.

The field masks depend on companion generated SDMA 4.4.2 offset definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_offset.h`, to bind names such as `SDMA_RLC6_RB_CNTL` to actual register addresses. This `_sh_mask.h` file defines bit positions only; it does not define register offsets, base indices, reset defaults, legal enum values, or access semantics.

Expected consumers are AMDGPU SDMA queue, scheduler, VM, reset, and diagnostics code that uses the generated ASIC register naming convention. Common AMD register helpers often token-paste register and field names into the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` forms, so both the numeric values and exact macro spelling are part of the API contract.

## Risks and Edge Cases

- The first line is a chunk-boundary split. `SDMA_RLC4_RB_CNTL` shift definitions and all earlier masks except `RB_VMID_MASK` are outside the requested range.
- The file ends at line 3300. There is no next in-file chunk after `SDMA_RLC7_MIDCMD_CNTL`, but merged documentation still needs earlier chunks for the full file context and include guard.
- Generated shift/mask constants are not locally validated. A wrong shift, mask, or macro name can compile cleanly while packing or decoding the wrong MMIO bits.
- Several fields control queue enablement, VMID selection, pointer writeback, doorbell signaling, AQL packet interpretation, context switching, and preemption. Misuse by consumers can hang a queue, lose host write-pointer updates, corrupt context restore state, or misattribute commands to the wrong VMID.
- Multi-bit selector or size fields expose width and position only. This chunk does not state legal values for ring size, writeback timer, polling frequency, IB size, AQL packet size, packet step, split state, exception code, or outstanding-watermark thresholds.
- Status, captured, pending, idle, and error/log fields may have sticky, read-clear, write-one-to-clear, or hardware-updated behavior that is not visible here. Correct access semantics require external register documentation or existing driver access patterns.
- Address fields have alignment masks. Callers must provide aligned DMA/GPU addresses before applying shifts and masks; the header does not guard against truncation of low bits.
- `L`-suffixed masks with high bits set, such as `0x80000000L`, should be handled with unsigned MMIO types in consumers to avoid signed-integer surprises.
- RLC4 through RLC7 are structurally nearly identical. Copy/paste or generated-table drift can easily mix a field from the wrong RLC queue instance while still compiling.

## Unresolved Cross-Chunk References

- Previous lines are required to complete `SDMA_RLC4_RB_CNTL`, including its comment, all shift definitions, and masks before `RB_VMID_MASK`.
- Earlier chunks in this file are required to document SDMA global, GFX/PAGE, and RLC0-RLC3 field families and to recover the opening include guard.
- The companion SDMA 4.4.2 offset header is required to map these field masks to MMIO addresses.
- Runtime SDMA driver code is required to resolve setup order, reset and freeze interactions, preemption sequencing, doorbell behavior, polling intervals, writeback timing, AQL packet semantics, and status/error clear rules.
- The generator or authoritative hardware register database is not visible in this chunk, so semantic interpretation beyond names, masks, and bit positions remains externally defined.
