# Chunk Research: chunk_4a3c6adbc3a0_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_sh_mask.h`
Line range: 2570-2948

## Scope

This chunk is the final slice of the generated SDMA1 4.2 shift/mask header. It begins with the last mask macro for `SDMA1_RLC5_MIDCMD_CNTL__ALLOW_PREEMPT_MASK`, then defines complete field shift and mask macro groups for SDMA1 RLC queue instances 6 and 7, and ends with the file's closing `#endif`.

The content is data-only C preprocessor API. It contains no structs, enums, functions, inline helpers, or executable statements. The visible register families are the per-RLC ring-buffer, indirect-buffer, context/status, doorbell, watermark, context-save-area, preemption, polling, AQL, minor pointer update, and mid-command registers for `SDMA1_RLC6_*` and `SDMA1_RLC7_*`.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `SDMA1_<REGISTER>__<FIELD>__SHIFT` and `SDMA1_<REGISTER>__<FIELD>_MASK`.
- The first line is a cross-chunk tail for `SDMA1_RLC5_MIDCMD_CNTL`; the corresponding RLC5 `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT` shift/mask definitions start before this chunk.
- `SDMA1_RLC6_RB_CNTL` and `SDMA1_RLC7_RB_CNTL` define the same fields: `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, `RPTR_WRITEBACK_TIMER`, `RB_PRIV`, and `RB_VMID`.
- Ring address and pointer registers expose full-width or aligned address/offset fields: `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`.
- `RB_WPTR_POLL_CNTL` provides polling-control fields for enable, byte swap, F32 polling, frequency, and idle poll count.
- `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN` describe indirect-buffer enablement, VMID selection, base address, current offsets, and remaining sub-buffer size.
- `CONTEXT_STATUS` exposes status bits for selected, idle, expired, exception, context-switch ability/readiness, preempted state, and preemption disable.
- `DOORBELL`, `DOORBELL_LOG`, and `DOORBELL_OFFSET` define enable/capture, logged backend error/data, and aligned doorbell offset fields.
- `CSA_ADDR_LO` and `CSA_ADDR_HI` define the context-save-area address fields; `PREEMPT` defines the `IB_PREEMPT` request bit.
- `RB_AQL_CNTL` defines AQL enablement, packet size, and packet step; `MINOR_PTR_UPDATE` defines a single enable bit.
- `MIDCMD_DATA0` through `MIDCMD_DATA8` are full 32-bit data payload registers. `MIDCMD_CNTL` defines `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.

The RLC6 and RLC7 macro groups are structurally identical in this chunk. The matching offset header places RLC6 at `mmSDMA1_RLC6_RB_CNTL` offset `0x0380` through `mmSDMA1_RLC6_MIDCMD_CNTL` offset `0x03c9`, and RLC7 at `mmSDMA1_RLC7_RB_CNTL` offset `0x03e0` through `mmSDMA1_RLC7_MIDCMD_CNTL` offset `0x0429`.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed through C preprocessor token pasting and register helper macros.

The typical consuming flow is:

1. `sdma_v4_0.c` includes `sdma1/sdma1_4_2_offset.h` and this matching shift/mask header.
2. Driver code or register helper macros name a register field, for example `REG_SET_FIELD(value, SDMA1_RLC6_RB_CNTL, RB_ENABLE, 1)`.
3. `REG_FIELD_SHIFT(reg, field)` expands to `reg##__##field##__SHIFT`, and `REG_FIELD_MASK(reg, field)` expands to `reg##__##field##_MASK`.
4. `REG_SET_FIELD` and `REG_GET_FIELD` use these constants to pack or extract bitfields before MMIO register writes or after MMIO register reads.

This chunk affects runtime behavior indirectly: incorrect shift or mask values can cause callers to set the wrong bits when enabling rings, configuring writeback/polling, selecting VMIDs, setting doorbells, handling preemption, or interpreting status.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe bit layout for SDMA1 RLC6/RLC7 hardware registers.
- Consumer state includes ring buffer enablement and size, read/write pointer offsets, write pointer polling addresses and cadence, indirect-buffer state, context-switch/preemption status, doorbell capture/logging, outstanding read/write watermarks, context-save-area addresses, AQL packet controls, and mid-command resume data.
- Address alignment is encoded in masks and shifts: several low address bits are masked off, such as `RB_RPTR_ADDR_LO__ADDR_MASK 0xFFFFFFFCL`, `IB_BASE_LO__ADDR_MASK 0xFFFFFFE0L`, `DOORBELL_OFFSET__OFFSET_MASK 0x0FFFFFFCL`, and `CSA_ADDR_LO__ADDR_MASK 0xFFFFFFFCL`.
- VM/context state is visible through `RB_VMID` in ring control and `CMD_VMID` in indirect-buffer control; consumers must preserve unrelated bits when updating these fields.

## Dependencies

- Direct consumer include: `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c` includes `sdma1/sdma1_4_2_sh_mask.h` together with `sdma1/sdma1_4_2_offset.h`.
- Known direct register users in `sdma_v4_0.c` golden settings reference `mmSDMA1_RLC6_RB_RPTR_ADDR_LO`, `mmSDMA1_RLC6_RB_WPTR_POLL_CNTL`, `mmSDMA1_RLC7_RB_RPTR_ADDR_LO`, and `mmSDMA1_RLC7_RB_WPTR_POLL_CNTL`; the corresponding field definitions in this chunk describe the affected `ADDR`, `RPTR_WB_IDLE`, `ENABLE`, `SWAP_ENABLE`, `F32_POLL_ENABLE`, `FREQUENCY`, and `IDLE_POLL_COUNT` fields.
- The companion offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_offset.h`; it supplies the `mmSDMA1_RLC6_*` and `mmSDMA1_RLC7_*` register offsets and base indexes.
- Field helper dependencies are in `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h`, especially `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- Related generated headers for other SDMA/GC revisions, such as `sdma1_4_2_2_sh_mask.h`, `gc_10_1_0_default.h`, and `gc_10_3_0_default.h`, provide comparison/default data but are separate ASIC contracts.

## Risks And Invariants

- Numeric fidelity is the central invariant. These generated masks and shifts must match the hardware register database exactly; a one-bit shift error can silently program or read a neighboring field.
- Shift/mask pairs must stay synchronized. For example, `RB_VMID__SHIFT 0x18` must pair with `RB_VMID_MASK 0x0F000000L`, and `CMD_VMID__SHIFT 0x10` must pair with `CMD_VMID_MASK 0x000F0000L`.
- RLC6 and RLC7 are intentionally duplicated per-instance blocks. Copy/paste or regeneration errors that mix `RLC6` and `RLC7` names would compile in many contexts but address or decode the wrong queue instance.
- Aligned address fields intentionally reserve low bits. Treating masked-off bits as usable address data can lose flags such as `RPTR_WB_IDLE` or misalign writeback, polling, doorbell, or CSA addresses.
- `CONTEXT_STATUS__EXCEPTION_MASK 0x00000070L` spans multiple bits starting at shift `0x4`; consumers must treat it as a multi-bit field rather than a Boolean bit.
- The chunk begins mid-register group with the final RLC5 mask. Chunk-local validators must not interpret that as a complete RLC5 definition.
- The chunk closes the include guard at line 2948. Any merge or slicing operation must preserve the single closing `#endif` for the full header, not duplicate it in intermediate generated fragments.
- Manual edits are high risk because token-pasting helper macros depend on exact spelling: `SDMA1_RLC7_MIDCMD_CNTL__ALLOW_PREEMPT_MASK` is an API name, not just documentation.

## Unresolved Cross-Chunk References

- The beginning of `SDMA1_RLC5_MIDCMD_CNTL` is in the previous chunk; only `ALLOW_PREEMPT_MASK` is visible here.
- Earlier chunks define the SDMA1 global, GFX, PAGE, and RLC0-RLC5 field groups that establish the repeated per-queue pattern used by RLC6 and RLC7.
- Runtime call paths that actually program RLC6/RLC7 queue state are outside this chunk; the visible direct use is limited to golden settings plus generic shift/mask helper inclusion.
- Default reset values for the exact SDMA1 4.2 RLC6/RLC7 fields are not provided in this chunk. Comparable GC default headers show related SDMA1 RLC defaults, but those are separate generated files.
- Hardware semantics beyond field names, such as the legal values for `RB_SIZE`, `RPTR_WRITEBACK_TIMER`, `FREQUENCY`, `IDLE_POLL_COUNT`, `AQL_PACKET_SIZE`, `PACKET_STEP`, and `SPLIT_STATE`, require external ASIC documentation or consuming driver logic.
