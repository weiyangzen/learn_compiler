# Chunk Research: chunk_f44d1de52a97_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h`
Line range: 4851-5224

## Scope

This chunk is the final section of the generated SDMA 4.4.0 register-offset header. It contains only preprocessor definitions and the closing `#endif` for the file include guard. There are no functions, structs, enum declarations, inline helpers, executable statements, or comments in the requested line range.

The chunk begins inside the `regSDMA4_RLC3_*` MIDCMD register group, then defines complete RLC queue register groups for `regSDMA4_RLC4_*`, `regSDMA4_RLC5_*`, `regSDMA4_RLC6_*`, and `regSDMA4_RLC7_*`. Every register macro has a paired `<register>_BASE_IDX` macro, and every base index in this chunk is `0`.

## APIs And Macro Surface

The public surface exposed by this chunk is a set of C preprocessor constants for SDMA4 RLC queue register offsets:

- Tail of `regSDMA4_RLC3_MIDCMD_*`: lines 4851-4870 define `MIDCMD_DATA2` through `MIDCMD_DATA10` and `MIDCMD_CNTL`, with offsets `0x1d81a` through `0x1d823`.
- Full `regSDMA4_RLC4_*` block: lines 4871-4958 define ring-buffer, indirect-buffer, context, doorbell, preemption, AQL, pointer-update, and MIDCMD registers from `regSDMA4_RLC4_RB_CNTL` at `0x1d830` through `regSDMA4_RLC4_MIDCMD_CNTL` at `0x1d87b`.
- Full `regSDMA4_RLC5_*` block: lines 4959-5046 define the same register pattern from `regSDMA4_RLC5_RB_CNTL` at `0x1d888` through `regSDMA4_RLC5_MIDCMD_CNTL` at `0x1d8d3`.
- Full `regSDMA4_RLC6_*` block: lines 5047-5134 define the same register pattern from `regSDMA4_RLC6_RB_CNTL` at `0x1d8e0` through `regSDMA4_RLC6_MIDCMD_CNTL` at `0x1d92b`.
- Full `regSDMA4_RLC7_*` block: lines 5135-5222 define the same register pattern from `regSDMA4_RLC7_RB_CNTL` at `0x1d938` through `regSDMA4_RLC7_MIDCMD_CNTL` at `0x1d983`.
- Include-guard close: line 5224 closes `_sdma_4_4_0_OFFSET_HEADER`.

For each RLC queue, the register families follow this order:

- Ring buffer setup and producer/consumer pointers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, and `RB_RPTR_ADDR_LO`.
- Indirect buffer state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, and `IB_SIZE`.
- Queue/context status and notification: `SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, and `DOORBELL_OFFSET`.
- Save/preemption and polling support: `CSA_ADDR_LO`, `CSA_ADDR_HI`, `IB_SUB_REMAIN`, `PREEMPT`, `DUMMY_REG`, `RB_WPTR_POLL_ADDR_HI`, `RB_WPTR_POLL_ADDR_LO`, `RB_AQL_CNTL`, and `MINOR_PTR_UPDATE`.
- Mid-command save/restore registers: `MIDCMD_DATA0` through `MIDCMD_DATA10`, plus `MIDCMD_CNTL`.

The offset pattern is regular. `RLC4`, `RLC5`, `RLC6`, and `RLC7` start at `0x1d830`, `0x1d888`, `0x1d8e0`, and `0x1d938` respectively, a stride of `0x58` registers per RLC queue. Within each queue, `STATUS` begins `0x28` after `RB_CNTL`, and `MIDCMD_DATA0` begins `0x40` after `RB_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control-flow effect is the final `#endif`, which closes the header guard opened earlier in the file. Inclusion of this header makes the macros available to C translation units; omission or corruption of the closing guard would affect preprocessing of all later included text in the same translation unit.

Any operational control flow involving these registers is downstream. Code that includes this header can pass these macro offsets into AMDGPU register access helpers such as `RREG32`, `WREG32`, or SOC15 register helpers, but this chunk itself does not invoke those helpers.

## State Modeled By The Registers

The macros model memory-mapped hardware register addresses for SDMA engine 4 RLC queues 3 through 7:

- Ring-buffer state: base addresses, high-address halves, read pointers, write pointers, write-pointer polling control, and read-pointer writeback addresses.
- Indirect-buffer state: IB control, read pointer, current offset, base address, and submitted size.
- Queue status and scheduling state: context status, current status, skip control, watermark, minor pointer update, and AQL control.
- Doorbell state: doorbell register, doorbell log, and doorbell offset for queue notification.
- Context save/preempt state: context-save-area low/high address, remaining IB sub-work, preempt control, and dummy register.
- Mid-command state: `MIDCMD_DATA*` and `MIDCMD_CNTL` likely provide hardware-visible state for saving or resuming an in-flight SDMA command sequence.

The `_BASE_IDX` constants are all `0`, tying these offsets to the same register-base index used by the rest of this `regSDMA*` generated header. Other SDMA 4.x generated headers in the tree may use `mmSDMA*` names and base index `1`, so callers must not assume base-index compatibility across generated header variants.

## Dependencies

This chunk depends on the earlier header structure:

- The file-level license and include guard are opened before this range.
- Earlier chunks define SDMA0-SDMA4 global and lower RLC queue offsets; this chunk closes the register map and cannot stand alone as a complete header without the preceding lines.
- Bit definitions for these registers, where present, are not in this file. The matching mask/shift header included by `sdma_v4_4.c` is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`.

The direct C consumer visible in this repository is `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c`, which includes both `sdma/sdma_4_4_0_offset.h` and `sdma/sdma_4_4_0_sh_mask.h`. That source primarily uses SDMA0 offsets plus per-instance offsets for RAS handling in the sampled code, but inclusion makes this chunk's SDMA4 RLC macro names part of the available compile-time register namespace.

## Risks And Invariants

- Generated-header risk: these constants are hardware ABI data. A single mistyped offset or base index can direct MMIO reads/writes to the wrong register, causing queue hangs, bad doorbell routing, incorrect preemption, or context corruption.
- Partial-group risk at the chunk boundary: lines 4851-4870 are only the tail of `RLC3_MIDCMD`. The corresponding `RLC3` ring-buffer, IB, status, and `MIDCMD_DATA0/1` macros are in the previous chunk.
- End-of-file risk: this range contains the closing `#endif`. Removing or moving it would break preprocessing for every inclusion of `sdma_4_4_0_offset.h`.
- Pattern dependency: `RLC4` through `RLC7` follow a regular `0x58` stride and have the same internal register ordering. Any future regenerated copy should preserve that pattern unless the hardware spec changes.
- Naming compatibility risk: these macros use `regSDMA4_RLC*` names, while nearby SDMA4 generated headers can expose `mmSDMA4_RLC*` names with different relative offsets and base indices. Consumers must include the header matching the target ASIC/register addressing scheme.
- Sparse offset risk: each RLC queue has holes between `DOORBELL` and `STATUS`, between `CSA_ADDR_HI` and `IB_SUB_REMAIN`, and between `MINOR_PTR_UPDATE` and `MIDCMD_DATA0`. These gaps appear intentional in the generated map and should not be compacted by consumers.

## Unresolved Cross-Chunk References

- The file-level address block and base-address comments are above this range. Those earlier lines are needed to explain the physical aperture backing these offset values.
- The beginning of the `regSDMA4_RLC3_*` block is in the previous chunk, including `RLC3_RB_*`, `RLC3_IB_*`, status/doorbell/context/preempt registers, and `RLC3_MIDCMD_DATA0/1`.
- Earlier chunks define SDMA0-SDMA3 and likely earlier SDMA4 RLC queue groups. Those are required to compare whether RLC queue layouts and strides are uniform across all SDMA instances.
- Register field semantics are outside this offset file and should be read from `sdma_4_4_0_sh_mask.h` or the relevant AMD register specification.
- Runtime usage of these exact `regSDMA4_RLC4` through `regSDMA4_RLC7` macros was not visible outside this header in the sampled `rg` searches; downstream use may be indirect, generated, or absent in this source subset.
