# Chunk Research: chunk_3678f98b77bc_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 2593-5178

## Scope

This chunk is a generated AMD GC 10.3.0 register shift/mask header slice. It contains only preprocessor constants and register grouping comments: 2,125 `#define`s in the requested range, split into 1,064 `__SHIFT` constants and 1,061 `_MASK` constants. There are no functions, types, executable statements, include directives, or local conditionals.

The range starts inside `SDMA0_RLC6_CONTEXT_STATUS`, so only the final three mask definitions for that register are visible before the next group starts at `SDMA0_RLC6_DOORBELL`. It then completes the tail of SDMA0 RLC6, all visible SDMA0 RLC7 queue field metadata, the `gc_sdma1_sdma1dec` address-block marker, SDMA1 global/control/status/UTCL1 metadata, SDMA1 GFX and PAGE queue metadata, and SDMA1 RLC0 through RLC4 queue metadata. The range ends inside `SDMA1_RLC5_RB_CNTL`, after the first six shift definitions for that register; its remaining shifts and masks continue after line 5178.

## APIs And Data Contract

The API surface is the macro namespace consumed by AMDGPU register helper code. Each hardware field is exposed as paired constants:

- `REGISTER__FIELD__SHIFT`: the low bit of `FIELD` within `REGISTER`.
- `REGISTER__FIELD_MASK`: the already-positioned bit mask for `FIELD`.

Representative families in this chunk include `SDMA1_CNTL__AUTO_CTXSW_ENABLE__SHIFT`/`_MASK`, `SDMA1_STATUS_REG__MC_WR_IDLE__SHIFT`/`_MASK`, `SDMA1_UTCL1_INV0__GPUVM_INV_MODE__SHIFT`/`_MASK`, and repeated queue fields such as `SDMA1_RLC3_RB_CNTL__RB_ENABLE__SHIFT`/`_MASK`.

Consumers are expected to use token-pasting helpers such as AMD `REG_SET`, `REG_GET`, `REG_FIELD_VALUE`, or similar macros that derive shift and mask names from a register token and a field token. This makes the textual naming contract as important as the numeric values: changing a macro name breaks helper expansion, while changing a value can silently pack or decode the wrong hardware bits.

## Register Families Covered

The first visible section finishes SDMA0 RLC6 and then defines SDMA0 RLC7 queue metadata:

- `SDMA0_RLC6_*` tail fields cover context status masks, doorbell enable/capture state, write-pointer update status, doorbell log data, outstanding read/write watermarks, doorbell offset, context-save-area address, IB preempt/subremain state, write-pointer polling address, AQL control, minor pointer update, and mid-command data/control fields.
- `SDMA0_RLC7_*` is a complete queue-register pattern covering ring-buffer control/base/read/write pointers, write-pointer polling, read-pointer writeback address, IB control/base/size/offset, skip count, context status, doorbell, status/log, watermarks, CSA address, preempt, AQL, minor pointer update, and mid-command state.

The central SDMA1 decoder/control section starts at the `gc_sdma1_sdma1dec` marker and covers:

- SDMA1 decoder start and global timestamp registers.
- Power, clock, and general SDMA control registers including context switching, command execution, trap enable, halt/freeze, power-gating, and clock-gating bits.
- Addressing and memory layout metadata such as global byte address configuration, tiling configuration, physical address low/high fields, hole address fields, and HBM page configuration.
- Status and diagnostic registers: `STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, `STATUS5_REG`, AQL status, error log, EDC counters, scratch RAM, timestamp control, queue-reset request, and dummy/public debug registers.
- Atomic, burst, credit, and relaxed-ordering controls.

The UTCL1 section defines SDMA1 translation-cache and invalidation metadata:

- `SDMA1_UTCL1_CNTL` and `SDMA1_UTCL1_WATERMK` configure redo behavior, response mode, invalidation forcing, request credits, and request/invalidation/XNACK watermarks.
- `SDMA1_UTCL1_RD_STATUS` and `SDMA1_UTCL1_WR_STATUS` expose FIFO empty/full state, page fault/null state, L2 idle state, merge state, XNACK timeout, DCC page status, atomic/write-specific status, and related status flags.
- `SDMA1_UTCL1_INV0/1/2` describe GPUVM/CPF invalidation request controls, invalidation address low, VMID vector, pending count, invalidation mode, tag, and heavy/from-CPF status.
- `SDMA1_UTCL1_RD_XNACK*`, `WR_XNACK*`, `TIMEOUT`, and `PAGE` expose XNACK address/vector/VMID fields, read/write XNACK limits, VM hold controls, request type, and page address fields.

The later queue sections repeat the same SDMA queue register schema for `SDMA1_GFX`, `SDMA1_PAGE`, and `SDMA1_RLC0` through `SDMA1_RLC4`, then begin `SDMA1_RLC5_RB_CNTL`. Each complete queue family includes ring-buffer control, base, read/write pointers, write-pointer polling, IB control/base/size/offset, context status, doorbell, status/log, watermarks, CSA address, preemption, AQL control, minor pointer update, and mid-command data/control fields.

## Control Flow

There is no local control flow. Runtime behavior emerges when other driver code includes this header and uses these constants to read, write, or modify SDMA hardware registers.

Typical external flow is:

1. Driver code chooses an SDMA engine and queue/register block, such as SDMA1 GFX, PAGE, or RLC queue state.
2. A register helper expands a register/field token into the corresponding `__SHIFT` and `_MASK` macros from this file.
3. The helper composes a register value or extracts a field by applying the mask and shift.
4. Hardware state changes or status is observed through MMIO/indirect register access defined outside this chunk.

This chunk does not encode ordering constraints, polling loops, timeout policy, reset sequencing, interrupt handling, or lock ownership. Those rules must live in SDMA driver code or hardware programming guides.

## State And Semantics

The state modeled here is hardware register layout, not software storage. The macros define bit positions for SDMA ring buffers, indirect buffers, doorbells, write-pointer polling, AQL packets, mid-command preemption restore data, context switching, power/clock controls, UTCL1 translation/invalidation state, EDC/error counters, and queue reset/status reporting.

Several field patterns imply stateful hardware side effects when written by consumers:

- `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RB_PRIV`, `RB_VMID`, and `RPTR_WRITEBACK_*` configure queue ring-buffer operation and read-pointer writeback.
- `IB_ENABLE`, `IB_SWAP_ENABLE`, `SWITCH_INSIDE_IB`, `CMD_VMID`, `IB_BASE_*`, `IB_SIZE`, `IB_RPTR`, and `IB_OFFSET` describe indirect-buffer execution state.
- `DOORBELL__ENABLE`, `DOORBELL__CAPTURED`, `DOORBELL_OFFSET`, and `STATUS__WPTR_UPDATE_*` participate in host-to-GPU queue update signaling.
- `CONTEXT_STATUS` and `PREEMPT` fields expose or request context switch, idle, exception, preempted, and preempt-disable state.
- `FREEZE`, `F32_CNTL`, `POWER_CNTL`, `CLK_CTRL`, and `CLOCK_GATING_REG` fields affect execution, firmware processor control, and power/clock behavior.
- `UTCL1_*` fields affect GPU virtual-memory invalidation, redo/XNACK handling, page-fault reporting, request watermarks, and VMID-scoped invalidation.
- `EDC_*`, `ERROR_LOG`, `STATUS*`, and `QUEUE_RESET_REQ` fields are diagnostic or recovery-related and may be sticky, self-clearing, or write-one-to-clear depending on definitions outside this header.

The mask values are already shifted. Consumers must not shift the mask again, and they must ensure input values are range-limited before shifting into the masked position. This header does not provide validation.

## Dependencies

This chunk depends on the surrounding generated header for the include guard, license, and earlier/later portions of split register groups. It also depends on paired GC 10.3.0 register address headers that define the actual register offsets or indices; this file only defines field positions and masks.

Visible or likely consumers include AMDGPU SDMA, queue-management, reset, VM/TLB invalidation, and diagnostic code that includes GC 10.3.0 ASIC register headers. The macro naming convention is tied to common AMD register helper infrastructure that token-pastes register and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

The SDMA1 queue families mirror earlier SDMA0 queue families, so cross-engine code may assume equivalent field names after substituting `SDMA0`/`SDMA1` and queue prefixes such as `GFX`, `PAGE`, and `RLCn`. That equivalence is generated here but the code that relies on it is outside the chunk.

## Risks And Edge Cases

- The first lines are a partial register group. `SDMA0_RLC6_CONTEXT_STATUS` shift definitions and earlier masks are in the previous chunk, so a chunk-local merge cannot reconstruct that full register entry.
- The final lines are also partial. `SDMA1_RLC5_RB_CNTL` begins at line 5172 but only six shift definitions are included before the range ends; remaining shifts and all masks are in the next chunk.
- Generated shift/mask pairs have no local consistency checks. A wrong shift, mask, or field name can compile successfully while causing incorrect MMIO bit packing.
- Several fields control queue enablement, preemption, VM invalidation, clock/power gating, and reset behavior. Misuse in consumer code can hang an SDMA queue, lose write-pointer updates, break VM invalidation ordering, or hide fault status.
- Reserved and diagnostic fields are exposed as plain masks. The header does not say whether reserved bits must be preserved, written as zero, or ignored.
- Status fields such as idle, fault, timeout, queue reset, EDC counter, and error-log bits may have read-clear or write-one-to-clear behavior not encoded here. Correct access semantics require external register documentation or existing driver access patterns.
- Repeated queue schemas are easy to confuse. Accidentally mixing `SDMA1_GFX_*`, `SDMA1_PAGE_*`, and `SDMA1_RLCn_*` macros can target a structurally similar but semantically different queue.
- Address fields often mask alignment bits, for example low address fields shifted by 2 or 5. Consumers must supply addresses with the required hardware alignment.

## Unresolved Cross-Chunk References

- The previous chunk is needed to complete `SDMA0_RLC6_CONTEXT_STATUS`, including its register comment and shift definitions for `SELECTED`, `IDLE`, `EXPIRED`, `EXCEPTION`, `CTXSW_ABLE`, `CTXSW_READY`, `PREEMPTED`, and `PREEMPT_DISABLE`.
- The next chunk is needed to complete `SDMA1_RLC5_RB_CNTL`, including later shift definitions and all masks for that register.
- Address definitions for every register named here are outside this shift/mask chunk, likely in the paired GC 10.3.0 offset/header files.
- Runtime users of these fields are outside the chunk. Sequencing for SDMA queue setup, doorbell programming, VM invalidation, reset, freeze/preempt handling, and EDC/error recovery cannot be proven from this header slice alone.
- The generator or hardware register specification that produced this file is not visible, so semantic interpretation beyond names, shifts, and masks remains externally defined.
