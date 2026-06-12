# Chunk Research: chunk_835e79c3e0d8_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`
Line range: 1-2608

## Scope

This chunk is the opening slice of the generated SDMA 4.4.0 shift/mask header. It starts with the AMD MIT-style license, opens the `_sdma_4_4_0_SH_MASK_HEADER` include guard, declares the `sdma0_sdma0dec` address block, and then defines bitfield shift and mask macros for SDMA0 registers.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The visible definitions cover SDMA0 global/public controls, status and error reporting, UTCL1 translation/cache controls, performance counters, RAS-related fields, the GFX and PAGE queue contexts, complete RLC queue contexts 0-5, and the beginning of RLC6. The chunk ends after `SDMA0_RLC6_MIDCMD_DATA3__DATA3_MASK`, while the rest of the RLC6 mid-command data group continues in the next chunk.

## APIs And Data Defined

- The public API surface is a large set of preprocessor constants named like `SDMA0_<REGISTER>__<FIELD>__SHIFT` and `SDMA0_<REGISTER>__<FIELD>_MASK`.
- `*_SHIFT` constants define the low bit position for a register field; `*_MASK` constants define the field mask within the 32-bit register value. Examples include `SDMA0_POWER_CNTL__PG_CNTL_ENABLE_MASK`, `SDMA0_GFX_RB_CNTL__RB_SIZE__SHIFT`, and `SDMA0_RLC6_MIDCMD_DATA3__DATA3_MASK`.
- The chunk contains 2,113 visible `#define` lines, including the include guard, and 464 `//SDMA0_*` register section comments.
- Most full-width data registers use shift `0x0` and mask `0xFFFFFFFFL`, for example microcode data, ring base/ptr high and low words, dummy registers, scratch RAM data, and mid-command payload words.
- Address or pointer low-word fields encode alignment in the mask and shift: ring read-pointer writeback low addresses and write-pointer poll low addresses use shift `0x2` with `0xFFFFFFFCL`; indirect buffer base low registers use shift `0x5` with `0xFFFFFFE0L`; IB offsets use shift `0x2` with `0x003FFFFCL`.
- Queue control blocks share a repeated shape across `GFX`, `PAGE`, and `RLC0` through the visible part of `RLC6`: ring-buffer control, base, read/write pointers, write-pointer polling, read-pointer writeback address, IB control/base/size/offset, skip count, context status, doorbell state/log/offset, watermarks, CSA address, preemption, AQL control, minor pointer update, mid-command data words, and mid-command control.

Major visible register families include:

- Global SDMA0 controls: microcode address/data, VF enable, context group boundary, power control, clock control/status, general control, chicken bits, graphics address configuration, read-pointer/IB fetch helpers, program stream, freeze, phase quantums, BA threshold, ID/version, and physical address registers.
- Status and diagnostics: `SDMA0_STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, `ERROR_LOG`, `RAS_STATUS`, `CLK_STATUS`, and EDC counters.
- UTCL1 translation/cache state: control, watermarks, read/write status, invalidation registers, read/write XNACK status, timeout, page fields, and related ordering controls.
- Performance and credit controls: SDMA perf-counter configuration/result/misc/counter registers, F32 controls/counter, credit control, ULV control, and burst/HBM page configuration.
- RAS field macros consumed by RAS tables, especially `SDMA0_EDC_COUNTER`, `SDMA0_EDC_COUNTER2`, `SDMA0_RAS_STATUS`, and `SDMA0_STATUS4_REG`.
- Queue and context blocks for the GFX ring, PAGE ring, and RLC compute queues 0-6. RLC0 through RLC5 are complete in this chunk; RLC6 is partial.

## Control Flow

There is no runtime control flow in this header chunk. The macros are consumed by C code during compilation to compose register values and extract field values.

The typical consuming flow is:

1. SDMA 4.4 code includes `sdma_4_4_0_offset.h` for register offsets and this file for field shifts/masks.
2. Register access helpers such as `SOC15_REG_FIELD(...)`, `REG_SET_FIELD(...)`, `REG_GET_FIELD(...)`, and direct bit operations paste a register and field name into the `SDMA0_<REGISTER>__<FIELD>__SHIFT` and `SDMA0_<REGISTER>__<FIELD>_MASK` macros.
3. Driver code reads or writes an MMIO register using the offset header, then uses these masks and shifts to update only selected bits.
4. The hardware-visible control flow happens in consumers: enabling rings, doorbells, IBs, preemption, writeback polling, power gating, clock gating, UTCL1 invalidation, and RAS status collection.

The chunk therefore affects control flow indirectly. A wrong shift or mask can enable the wrong bit, fail to clear a sticky status bit, corrupt a queue pointer field, or make a poll condition test the wrong hardware state.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register layout for SDMA0 of the SDMA 4.4.0 IP block.
- State affected by consumers includes SDMA power and clock behavior, command processor control bits, microcode access, virtual-function enablement, UTCL1 memory translation behavior, ordering policy, RAS/EDC counters, performance counters, ring-buffer state, IB execution state, writeback address state, doorbell capture/logging, queue watermarks, AQL packet handling, CSA addresses, and preemption/mid-command save state.
- Queue fields are especially stateful: `RB_ENABLE`, `RB_SIZE`, `RB_VMID`, writeback enable/timer bits, poll frequency/idle count, doorbell enable/captured bits, context idle/expired/preempted flags, and `IB_PREEMPT` all drive live queue scheduling and synchronization.
- Several fields intentionally expose packed status values rather than single bits, such as exception fields, XNACK fields, outstanding counters, fail counts, and SPLIT_STATE in mid-command control.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c` directly includes this header with the matching `sdma_4_4_0_offset.h`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h`; it provides the `regSDMA0_*` offsets that pair with these field definitions.
- The matching default-value header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_default.h`, which supplies reset/default register values for the same IP generation.
- Consumers depend on SOC15 and AMDGPU register helper macros from files such as `soc15.h` and core AMDGPU headers. These helpers expect the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- `sdma_v4_4.c` uses visible RAS field macros through `SOC15_REG_FIELD(SDMA0_EDC_COUNTER, ...)` and `SOC15_REG_FIELD(SDMA0_EDC_COUNTER2, ...)` when building the SDMA RAS field table.
- Related SDMA/KFD code in other IP generations uses the same macro shape for ring-control and queue-context fields, so this header must stay compatible with shared helper assumptions even when this particular file is only for SDMA 4.4.0.

## Risks And Invariants

- The main invariant is exact generated-register-layout fidelity. Any numeric change to a shift or mask can silently redirect a field update to the wrong bits of a live hardware register.
- Shift and mask pairs must describe the same bit range. Consumers commonly combine them through generic macros, so a correct mask with an incorrect shift, or the reverse, can corrupt neighboring fields.
- The generated macro names are part of the API. Renaming `SDMA0_RLC0_RB_CNTL__RB_ENABLE_MASK`, changing instance prefixes, or changing field suffix spelling can break token-pasting consumers at compile time.
- Repeated queue-context blocks must remain structurally aligned across `GFX`, `PAGE`, and `RLC0`-`RLC7`. Copy/paste or regeneration drift in one RLC instance could compile while only breaking a subset of hardware queues.
- The `*_LO` address masks encode alignment requirements. Relaxing masks such as `0xFFFFFFFCL` or `0xFFFFFFE0L` would let software program invalid low address bits; tightening them could truncate valid addresses.
- Full-width masks with `L` suffix rely on consumers treating the values as 32-bit register fields. Signedness-sensitive code should avoid assuming these are positive signed integers when high bits are set, such as `0xFFFFFFFFL` or `0xFC000000L`.
- Status and error fields may be write-one-to-clear, sticky, or hardware-updated in consuming code. A field-definition error can convert a status read into a destructive write or make RAS accounting unreliable.
- This chunk opens the include guard but does not close it. It is not a standalone syntactically complete header slice.

## Unresolved Cross-Chunk References

- Lines after 2608 contain the rest of the RLC6 mid-command data group, `SDMA0_RLC6_MIDCMD_CNTL`, all of `SDMA0_RLC7`, later SDMA instances, and the closing `#endif`.
- The visible range ends mid-pattern after `SDMA0_RLC6_MIDCMD_DATA3`; `DATA4` through `DATA10` and the RLC6 mid-command control fields are outside this requested chunk.
- Absolute MMIO addresses cannot be resolved from this file alone; they require `sdma_4_4_0_offset.h`, SOC15 base tables, and the per-instance offset logic in `sdma_v4_4.c`.
- Register reset values and default programming expectations require `sdma_4_4_0_default.h` and the driver initialization paths.
- Detailed hardware semantics for reserved fields, status-clearing behavior, queue scheduling rules, and UTCL1/doorbell interactions are not documented in this chunk and must be inferred from consumers or external AMD register specifications.
