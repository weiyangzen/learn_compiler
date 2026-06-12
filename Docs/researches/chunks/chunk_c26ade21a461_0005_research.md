# Chunk Research: chunk_c26ade21a461_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`
Line range: 10414-13013

## Scope

This chunk is a generated AMD SDMA 4.4.0 register shift/mask header segment. It contains only C preprocessor macros for register bit fields: `__SHIFT` constants and matching `__MASK` constants. There are no functions, structs, enums, includes, runtime branches, or local storage definitions in this range.

The range starts inside the `SDMA3_RLC4_RB_WPTR_POLL_CNTL` field list, then finishes the `SDMA3_RLC4` queue context. It covers complete `SDMA3_RLC5`, `SDMA3_RLC6`, and `SDMA3_RLC7` queue-context field groups, begins the `sdma0_sdma4dec` address block for `SDMA4`, covers global/control/status/UTCL1/performance/RAS fields, covers complete `SDMA4_GFX`, `SDMA4_PAGE`, `SDMA4_RLC0`, `SDMA4_RLC1`, and `SDMA4_RLC2` queue-context field groups, and ends inside the early `SDMA4_RLC3` queue-context fields.

## APIs and Definitions

The API surface is the exported macro names used by AMDGPU register-programming code to compose, mask, and decode SDMA register values. Each field generally appears as a pair:

- `REG__FIELD__SHIFT`: the least-significant bit position for the field.
- `REG__FIELD_MASK`: the bit mask for the field.

Major visible macro families:

- `SDMA3_RLC4` tail fields: read-pointer writeback address, indirect-buffer control/base/size/offset, skip count, context status, doorbell/status/logging, watermark, context-save address, preempt, AQL, minor pointer update, and mid-command data/control fields.
- Complete `SDMA3_RLC5`, `SDMA3_RLC6`, and `SDMA3_RLC7` contexts: ring-buffer control/base/read/write pointers, write-pointer polling, read-pointer writeback address, IB control and addressing, context status, doorbell, watermarks, CSA, AQL, minor pointer update, and mid-command capture/control registers.
- `SDMA4` public/global registers: microcode address/data, VF enable, public register type flags, context-group boundary, power and clock controls, global `SDMA4_CNTL`, chicken bits, global memory address configuration, fetched RPTR/IB offsets, program stream, status registers, burst/page/F32/freeze controls, phase quantum registers, EDC counters, atomics, physical address, error log, public dummy registers, scratch RAM, copy-engine control, RAS, and clock status.
- `SDMA4_UTCL1` fields: control and watermarks, read/write status bitmaps, invalidation controls, XNACK read/write metadata, timeout, and page controls.
- `SDMA4_PERFCNT` fields: two performance counter config registers, result control, misc command control, and low/high result registers.
- Complete `SDMA4_GFX`, `SDMA4_PAGE`, `SDMA4_RLC0`, `SDMA4_RLC1`, and `SDMA4_RLC2` contexts using the same queue-context template as the RLC contexts: RB, IB, context status, doorbell, watermark, CSA, preempt, AQL, minor pointer, and mid-command fields.
- Partial `SDMA4_RLC3` context through `SDMA4_RLC3_IB_CNTL`.

Several field layouts repeat exactly across queue contexts. For example, `*_RB_CNTL` consistently defines `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, read-pointer writeback enable/swap/timer, `RB_PRIV`, and `RB_VMID`; `*_IB_CNTL` consistently defines `IB_ENABLE`, `IB_SWAP_ENABLE`, `SWITCH_INSIDE_IB`, and `CMD_VMID`; `*_CONTEXT_STATUS` consistently exposes selected/idle/expired/exception/context-switch/preempt bits.

## Control Flow

There is no executable control flow in this chunk. Control decisions happen in consuming driver code that selects a register macro at compile time and then uses register-access helpers or field-preparation macros to read, update, or test hardware state.

The only ordering visible here is generated register-layout ordering. It groups related fields by register comment and by hardware context, but this ordering does not imply execution sequencing by itself.

## State and Data Effects

The chunk describes hardware state but does not mutate it:

- Ring-buffer state: base addresses, read/write pointers, write-pointer polling controls, read-pointer writeback address, and AQL packet stepping.
- IB state: enable/swap controls, current IB read pointer/offset, base address, size, and remaining sub-IB size.
- Scheduling/context state: selected/idle/expired/exception, context-switch eligibility/readiness, preempted/preempt-disabled flags, preempt request, skip count, mid-command capture registers, and mid-command control.
- Doorbell state: enable/captured bits, doorbell offset, doorbell log data and bus-error flags.
- Global SDMA4 state: microcode access, power/clock gating, traps/interrupt enables, automatic context switch, memory/burst/chicken controls, EDC/RAS/error reporting, UTCL1 translation/cache status, atomics, performance counters, scratch RAM, and ULV/power-idle controls.

The macros are compile-time constants. Runtime side effects occur only when external code uses them to construct MMIO writes or decode MMIO reads.

## Dependencies

This header relies on the generated AMD ASIC register naming contract:

- Callers need this mask/shift header together with the matching SDMA 4.4.0 register-offset header so that a register address and its field layout are paired correctly.
- Consuming code typically combines these constants with AMDGPU register helpers and field helpers such as shifting, masking, `REG_SET_FIELD`-style update macros, or direct bit tests.
- The macro names encode hardware blocks and contexts (`SDMA3_RLC*`, `SDMA4_GFX`, `SDMA4_PAGE`, `SDMA4_RLC*`); external queue setup, interrupt, power-management, virtualization, RAS, and performance-monitoring code determines which contexts are valid for a given ASIC configuration.
- Field semantics such as legal enumerated values, reset values, write-one-to-clear behavior, and required programming order are not encoded here; they must come from adjacent driver code, generated register databases, or hardware documentation.

## Risks and Invariants

- The file is generated hardware-description data. Manual edits are high risk because a one-bit shift or mask drift can silently write the wrong SDMA control bit or misdecode a status bit.
- Repeated queue-context layouts are an important invariant. `GFX`, `PAGE`, and `RLC0` through `RLC2` share field positions with the earlier `SDMA3_RLC5` through `RLC7` groups; inconsistent edits across one context would be suspicious unless backed by hardware documentation.
- Address and pointer fields have alignment constraints encoded in masks: many low-address fields start at bit 2 or bit 5, and high parts often use full 32-bit masks or 24-bit masks. Treating them as arbitrary unaligned byte addresses would be wrong.
- Several status fields are multi-bit values rather than booleans, including `EXCEPTION`, XNACK/status fields, queue IDs, performance selector ranges, and EDC counters. Callers must mask and shift instead of testing the whole mask as a single flag when the field is encoded.
- Reserved fields are present in global/control registers. Consumers should preserve reserved bits unless the surrounding driver intentionally writes known values.
- The chunk boundaries are not semantically closed: the first visible lines are masks for a register whose comment and shifts begin before line 10414, and the final visible lines are the start of `SDMA4_RLC3_IB_CNTL` with subsequent `RLC3` fields outside the chunk.

## Unresolved Cross-Chunk References

- Prior chunk: the start of `SDMA3_RLC4_RB_WPTR_POLL_CNTL`, including its register comment and shift definitions, plus earlier `SDMA3_RLC4` ring-buffer fields.
- Next chunk: the remainder of `SDMA4_RLC3` after `IB_CNTL` and likely later `SDMA4_RLC*` contexts or trailing SDMA4 register families.
- Matching offset definitions are outside this file range; without them this chunk supplies field layouts but not MMIO register addresses.
- Consuming AMDGPU code that programs queues, doorbells, UTCL1, power gating, RAS, and performance counters is outside this header chunk, so actual read/write ordering and synchronization requirements remain unresolved here.
- The generator or authoritative register database for `sdma_4_4_0_sh_mask.h` is not visible in the requested range.
