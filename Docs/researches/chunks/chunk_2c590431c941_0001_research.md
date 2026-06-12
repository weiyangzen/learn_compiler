# Chunk Research: chunk_2c590431c941_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 1-2592

## Scope and Role

This chunk is the opening segment of a generated AMD GC 10.3.0 register bitfield header. It covers the license/header guard and the start of the `gc_sdma0_sdma0dec` address block, defining preprocessor constants for SDMA0 register field shifts and masks.

There are no functions, types, storage definitions, or runtime branches in this range. The exported surface is entirely macro API: each register field is represented by a `REGISTER__FIELD__SHIFT` constant and a matching `REGISTER__FIELD_MASK` constant. Consumers combine these constants with MMIO register offsets from companion headers to compose, extract, and validate SDMA register values.

The visible chunk covers global SDMA0 decode/control/status registers, UTCL1 and XNACK/page/invalidation controls, clock/power/error/status registers, and queue-specific register families for `GFX`, `PAGE`, and `RLC0` through the beginning of `RLC6`. The line range ends inside the `SDMA0_RLC6_WATERMARK` definition group, so the final register family is incomplete in this chunk.

## Visible APIs

- Header guard API: `_gc_10_3_0_SH_MASK_HEADER` encloses this generated macro header.
- Macro naming contract: visible definitions follow `SDMA0_<REGISTER>__<FIELD>__SHIFT` and `SDMA0_<REGISTER>__<FIELD>_MASK`. This is the stable API consumed by AMDGPU register programming code and generated register helper macros.
- Full-width data fields are exposed for registers such as `SDMA0_DEC_START`, `SDMA0_GLOBAL_TIMESTAMP_LO/HI`, `SDMA0_PROGRAM`, `SDMA0_UCODE_CHECKSUM`, dummy registers, scratch data, interrupt status, and address low/high payload registers.
- SDMA0 global control macros include power management, clock control, command/control interrupts, chicken bits, address configuration, page/gateway controls, EDC/ECC controls, atomic controls, TLB/GCR command sizing and credits, tiling config, timestamp capture, queue reset requests, and status/idle reporting.
- UTCL1-related APIs define read/write status FIFO bits, watermarks, invalidation request controls, XNACK address/vector reporting, timeout limits, page request attributes, and relaxed-ordering LUT fields.
- Queue register APIs are repeated across `SDMA0_GFX_*`, `SDMA0_PAGE_*`, and `SDMA0_RLC0_*` through `SDMA0_RLC6_*` prefixes. Each queue family has ring buffer, indirect buffer, doorbell, context status, watermark, CSA address, preempt, AQL, minor pointer update, and mid-command data/control bitfield masks.

## Register Families and State Represented

- Decode and timestamp state: `DEC_START`, global timestamp low/high, and `PROGRAM` expose simple 32-bit values used to start or inspect SDMA decode/microcode-visible state.
- Power and clock state: `PG_CNTL`, `PG_CTX_*`, `POWER_CNTL`, `CLK_CTRL`, and `CLOCK_GATING_REG` describe power-gating command/status, context address/VMID, memory override, dynamic clock gating overrides, soft overrides, and clock-gate status bits.
- SDMA engine control: `SDMA0_CNTL`, `CHICKEN_BITS`, `CHICKEN_BITS_2`, `RD_BURST_CNTL`, `HBM_PAGE_CONFIG`, `RELAX_ORDERING_LUT`, and `CRD_CNTL` expose execution, preemption, page interrupts, context switching, copy efficiency, burst/watermark, relaxed ordering, and credit-tuning fields.
- Idle and fault status: `STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, and `STATUS5_REG` expose fine-grained SDMA pipeline idle/full/stall/fault indicators, command op status, active queue ID, SR-IOV activity flags, outstanding operations, and queue-enable status.
- Error and reliability state: `EDC_CONFIG`, `EDC_COUNTER`, `EDC_COUNTER_CLEAR`, `ERROR_LOG`, `EA_DBIT_ADDR_*`, and related status fields describe ECC/EDC enablement, single/double error reporting, clearing, and fault address/index visibility.
- Address and translation state: `GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_READ`, physical address low/high, UTCL1 control/status, UTCL1 invalidation registers, XNACK registers, page attributes, hole address registers, TLB/GCR control, and tiling config define SDMA's view of GPU memory layout and translation behavior.
- Queue state: `GFX`, `PAGE`, and `RLCn` queue families define per-queue ring buffer base/read/write pointers, writeback addresses, write-pointer polling, IB pointers/base/size, skip counts, context status, doorbells, doorbell logs, watermarks, CSA addresses, preempt control, AQL settings, and mid-command snapshot storage.

## Control Flow and Usage Pattern

- This header has no executable control flow. Its practical control flow is compile-time inclusion by AMDGPU driver code that writes or reads SDMA registers.
- The usual write pattern is: mask an input field value to the field width, shift it by `__SHIFT`, clear the destination register bits with the inverse `MASK`, then OR the shifted value into the register value before an MMIO write.
- The usual read pattern is: read the register, apply `FIELD_MASK`, then shift right by `FIELD__SHIFT` to obtain the decoded field value.
- Multi-register address programming is visible in repeated low/high address pairs. Some low address masks imply alignment constraints: for example several ring-buffer writeback, CSA, and doorbell offset low fields start at bit 2, while indirect buffer base low fields start at bit 5.
- Queue programming follows a repeated sequence implied by the macro groups: configure ring buffer base and size, configure read-pointer writeback and polling addresses, configure IB base/size/control, enable doorbell/AQL/preemption settings, and observe context/status/watermark fields.
- Status and fault handling is read-heavy: status masks expose idle, FIFO full/empty, page fault/null, XNACK timeout, outstanding request, and queue selection bits for polling, diagnostics, and recovery logic.

## Dependencies

- This header depends only on the C preprocessor and integer literal semantics. It intentionally contains no includes in this chunk.
- Meaningful use depends on companion AMD register address headers for GC 10.3.0, typically files that define the register offsets corresponding to these mask/shift names.
- Runtime consumers depend on AMDGPU MMIO helpers and register composition helpers elsewhere in the driver, such as code that reads/writes SDMA registers and uses generated `REG_SET_FIELD`-style macros.
- The macro values are hardware ABI data. Correctness depends on the upstream generated register database matching the GC 10.3.0 SDMA0 hardware block.
- Later chunks of the same file are required for the rest of SDMA0 queue families and likely additional address blocks. This chunk alone does not define the full header.

## Risks and Invariants

- The mask/shift pairs must remain paired exactly. A stale shift with a newer mask, or a mask copied from a sibling queue/register with a different layout, would silently program the wrong hardware bits.
- Many masks use high bits such as `0x80000000L` and full-width `0xFFFFFFFFL`. The `L` suffix can be signed on 32-bit long targets; consumers should operate with the driver's expected unsigned register types to avoid sign-extension surprises in intermediate expressions.
- Several fields are reserved but still named and masked. Treating reserved fields as freely programmable may violate hardware requirements; consumers should preserve reserved bits unless hardware documentation says otherwise.
- Repeated queue families are highly regular but not type-checked. A caller can accidentally combine an `SDMA0_RLC3_*` mask with an `SDMA0_RLC4_*` register offset and still compile.
- Address fields encode alignment by omitting low bits from masks. Writing unaligned addresses will truncate or drop low bits when standard mask/shift helpers are used.
- Full-width masks provide no range checking. Callers composing values into registers with multiple fields need to clear and mask explicitly; raw OR operations can leak bits across neighboring fields.
- Status registers include write-sensitive-looking names near control fields. Without the companion register access semantics, this chunk alone cannot distinguish read-only, write-1-to-clear, sticky, or destructive-read bits.
- The chunk ends inside `SDMA0_RLC6_WATERMARK`, so any analysis or generated tooling that assumes every `//REGISTER` marker has a complete shift/mask set within this chunk would misclassify the boundary.

## Unresolved Cross-Chunk References

- `SDMA0_RLC6_WATERMARK` starts before line 2592 and continues after the requested line range. The complete `RLC6` queue family, including later doorbell/CSA/preempt/AQL/mid-command registers, must be resolved in the next chunk.
- The rest of `gc_10_3_0_sh_mask.h` likely contains additional SDMA0 queues, SDMA1 or other GC block masks, and the closing header guard. Those are outside this chunk.
- Companion register offset definitions are not visible here, so this chunk cannot map masks to absolute MMIO addresses or register index spaces.
- The generated source of truth for these masks is not visible. Any regeneration rules, hardware version deltas, or validation scripts must be researched elsewhere.
- Runtime call sites are outside this file. This chunk shows what fields exist, but not which driver paths initialize SDMA queues, handle page faults/XNACKs, set clock gating, or perform reset/recovery.
