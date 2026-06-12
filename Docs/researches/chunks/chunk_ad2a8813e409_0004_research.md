# Chunk Research: chunk_ad2a8813e409_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`
Line range: 7811-10413

## Scope

This chunk is a generated C preprocessor bitfield header slice for AMD SDMA 4.4.0 registers. It contains no functions, structs, enums, executable statements, or include directives; its exported surface is `#define` constants for register field shifts and masks.

The range starts in the final mask line of `SDMA2_RLC5_RB_CNTL`, then covers the remainder of the `SDMA2_RLC5` RLC queue register group, complete `SDMA2_RLC6` and `SDMA2_RLC7` queue groups, and the start of the `sdma0_sdma3dec` address block. Inside the `SDMA3` block it covers global engine controls/status fields, UTCL1/invalidation/XNACK fields, performance/RAS/clock fields, full `GFX` and `PAGE` queue groups, full `RLC0` through `RLC3` queue groups, and the beginning of `SDMA3_RLC4`. The chunk ends after the shift definitions for `SDMA3_RLC4_RB_WPTR_POLL_CNTL`; that register's mask definitions continue after this range.

The chunk contains 2,120 visible `#define` lines: 435 with `SDMA2_RLC*` prefixes, 1,683 with `SDMA3_*` prefixes, and 2 with `CC_SDMA3_*` prefixes.

## APIs And Data Defined

- The public API is macro names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers use these names through AMDGPU register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_FIELD`, or equivalent token-pasting helpers.
- `SDMA2_RLC5`, `SDMA2_RLC6`, and `SDMA2_RLC7` define replicated RLC queue bitfields for ring buffer control, base addresses, read/write pointers, write-pointer polling, read-pointer writeback, indirect-buffer control and base/size, skip counts, context status, doorbell state/logging/offset, watermark limits, CSA addresses, IB sub-remaining, preemption, dummy registers, AQL control, minor pointer updates, and mid-command data/control.
- The `SDMA3` engine-wide fields cover firmware microcode access (`UCODE_ADDR`, `UCODE_DATA`), VF enable, public register typing, context boundary, power and clock controls, command/control bits, chicken bits, GPU memory address layout, read-pointer and IB fetch offsets, program stream, status registers, burst/HBM/F32/freeze/quantum settings, EDC counters, atomic controls, UTCL1 control/watermark/status, invalidation and XNACK capture, page behavior, relaxed ordering, physical address, error logging, dummy registers, performance counter configuration/results, credit control, ULV state, scratch RAM, CE control, RAS status, and clock status.
- `SDMA3_GFX`, `SDMA3_PAGE`, and `SDMA3_RLC0` through `SDMA3_RLC3` repeat the same queue schema seen in `SDMA2_RLC*`: `RB_CNTL`, `RB_BASE`, `RB_RPTR`, `RB_WPTR`, polling, IB control/base/size, context status, doorbell, status, watermark, CSA, preempt, AQL, minor pointer update, and `MIDCMD_DATA0` through `MIDCMD_DATA10` plus `MIDCMD_CNTL`.
- `SDMA3_RLC4` is only partially visible in this chunk. The chunk includes `RB_CNTL`, base and pointer fields, and the shift side of `RB_WPTR_POLL_CNTL`; the matching polling masks and subsequent RLC4 registers are outside the range.
- Common field semantics are repeated across queue instances: `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_*`, `RB_PRIV`, `RB_VMID`, `IB_ENABLE`, `IB_SWAP_ENABLE`, `SWITCH_INSIDE_IB`, `CMD_VMID`, `SELECTED`, `IDLE`, `EXPIRED`, `EXCEPTION`, `CTXSW_*`, `PREEMPTED`, `DOORBELL` `ENABLE`/`CAPTURED`, `WPTR_UPDATE_*`, `RD_OUTSTANDING`, `WR_OUTSTANDING`, `AQL_ENABLE`, `AQL_PACKET_SIZE`, `PACKET_STEP`, and mid-command `DATA_VALID`/`COPY_MODE`/`SPLIT_STATE`/`ALLOW_PREEMPT`.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly by controlling how driver code packs and unpacks MMIO register fields during SDMA initialization, queue setup, command submission, interrupt/RAS handling, polling, preemption, and diagnostics.

The typical consuming flow is:

1. A C source includes `sdma/sdma_4_4_0_offset.h` and this `sdma/sdma_4_4_0_sh_mask.h` header.
2. Register access helpers receive a register symbol and field symbol, then paste tokens to find the corresponding offset, mask, and shift macros.
3. The helper clears the masked field, shifts the new value by `__SHIFT`, applies `MASK`, and writes the resulting value to the register offset, or reads a register and extracts a masked field.
4. Queue setup code programs the ring base, write/read pointers, polling addresses, doorbell offset, IB settings, VMID, and status/preemption fields for the selected SDMA instance and queue.

For this chunk, queue-oriented control is represented by repeated `GFX`, `PAGE`, and `RLCn` register groups, while engine-wide control is represented by `SDMA3_CNTL`, `POWER_CNTL`, `CLK_CTRL`, `STATUS*_REG`, `UTCL1_*`, `PERFCNT_*`, and `RAS_STATUS` fields.

## State And Data Effects

- The chunk itself has no mutable state. Its constants are compile-time data used to construct hardware register values.
- Consumer writes using these fields can mutate SDMA engine power/clock state, trap and interrupt enables, data/fence swap behavior, mid-command preemption behavior, automatic context switching, queue enablement, ring size, queue privilege/VMID, read-pointer writeback behavior, doorbell state, IB execution state, AQL mode, and preemption state.
- Consumer reads using these fields can observe SDMA queue and engine state such as idle/full/empty conditions, packet readiness, semaphore stalls, context emptiness, UTCL1 FIFO fullness/emptiness, page faults/null pages, XNACK addresses/vectors, active queue IDs, RAS/ECC/NACK error status, clock status, and performance counter values.
- Several fields encode split 64-bit or aligned addresses. Examples include ring bases, IB bases, read-pointer writeback addresses, write-pointer poll addresses, CSA addresses, physical addresses, invalidation addresses, and XNACK addresses. Low-address alignment is represented by shifts such as `0x2`, `0x5`, or masks with low bits clear.
- Repeated queue groups are separate hardware state namespaces despite having identical field layouts. `SDMA3_GFX_RB_CNTL__RB_ENABLE_MASK` and `SDMA3_RLC0_RB_CNTL__RB_ENABLE_MASK` share values but apply to different registers.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c` directly includes this header together with `sdma/sdma_4_4_0_offset.h`.
- The matching offset header supplies the register address macros, while this file supplies the field packing/unpacking constants. Both halves are needed for symbolic register access.
- The macros depend on AMDGPU/SOC15 helper conventions from headers such as `soc15.h` and AMD register access helpers that paste register and field names into `__SHIFT` and `_MASK` symbols.
- RAS-related fields in this chunk are tied to AMDGPU RAS tables and helpers; for example `EDC_COUNTER`, `EDC_COUNTER2`, and `RAS_STATUS` fields are interpreted by RAS reporting code.
- The values are generated hardware contracts for SDMA 4.4.0. Closely related generated headers under `asic_reg/sdma2`, `asic_reg/sdma3`, and `asic_reg/gc` contain similar or duplicated field definitions for related IP blocks, but consumers of this combined SDMA 4.4.0 header require these exact macro names.

## Risks And Invariants

- Numeric mask/shift fidelity is the central invariant. A wrong shift or mask can silently write the wrong hardware bits while compiling cleanly.
- Register-field name fidelity is also an ABI-like requirement inside the driver. Token-pasting helpers will fail to compile if a macro is renamed, and may target the wrong field if a repeated queue prefix is copied incorrectly.
- The range has incomplete boundary registers. `SDMA2_RLC5_RB_CNTL` begins before line 7811, and `SDMA3_RLC4_RB_WPTR_POLL_CNTL` continues after line 10413. Chunk-local completeness checks must account for these cross-chunk continuations.
- Many fields are replicated across `SDMA2_RLC5-7`, `SDMA3_GFX`, `SDMA3_PAGE`, and `SDMA3_RLC0-4`. Duplicate masks are expected and are not evidence of accidental duplication.
- Reserved fields and status/control mixtures require care in consumers. Some registers include control bits, read-only status bits, interrupt clear bits, or reserved regions; blindly writing whole-register constants can disturb unrelated hardware state.
- Address fields have alignment encoded in masks. Consumers must not pre-shift or post-shift inconsistently with these macros, especially for low-address fields that start at bit 2 or bit 5.
- VMID, privilege, doorbell, polling, and preemption fields are security- and isolation-sensitive. Incorrect values can route commands to the wrong VM context, expose queues to the wrong privilege level, lose interrupts, or break preemption.
- Generated formatting is part of maintainability. Manual edits risk diverging from the ASIC register database and from sibling offset/mask headers.

## Unresolved Cross-Chunk References

- Lines before 7811 contain the beginning of `SDMA2_RLC5_RB_CNTL`, including its shift definitions and earlier masks. This chunk only sees the final `RB_VMID_MASK` line.
- Lines after 10413 contain the `SDMA3_RLC4_RB_WPTR_POLL_CNTL` mask definitions and the remainder of `SDMA3_RLC4`, likely followed by later RLC queue groups and the rest of the header.
- Absolute MMIO addresses cannot be resolved from this chunk alone; they require `sdma_4_4_0_offset.h`, SOC15 base tables, and SDMA instance offset logic.
- The actual programming sequences for queue setup, doorbells, polling, preemption, RAS handling, and UTCL1 fault/XNACK handling are outside this header, primarily in SDMA v4.4 AMDGPU implementation code and shared register helper macros.
- The generator source or hardware register database for SDMA 4.4.0 is not visible in this chunk, so field reset values, access permissions, and reserved-bit write requirements cannot be verified here.
