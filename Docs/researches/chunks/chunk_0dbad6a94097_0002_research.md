# Chunk Research: chunk_0dbad6a94097_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_sh_mask.h`
Line range: 2571-2956

## Scope

This chunk is the final section of a generated AMD SDMA4 4.4.2.2 register shift/mask header. It contains preprocessor constants only: no functions, structs, storage, or runtime logic. The chunk starts in the middle of the `SDMA4_RLC5_MIDCMD_CNTL` macro group, defines the complete `SDMA4_RLC6_*` and `SDMA4_RLC7_*` RLC queue/channel field masks, and ends the file with the header guard `#endif`.

The API surface exposed by the chunk is a set of `#define` names following the generated pattern:

- `SDMA4_<REGISTER>__<FIELD>__SHIFT`: bit shift for packing or extracting a hardware register field.
- `SDMA4_<REGISTER>__<FIELD>_MASK`: mask for the same hardware register field.

Consumers pair these field masks with matching MMIO address macros from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_offset.h`.

## APIs And Macro Surface

The visible source range provides the tail of `SDMA4_RLC5_MIDCMD_CNTL`, specifically `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT` shift/mask constants.

For `SDMA4_RLC6_*`, the chunk defines field constants for:

- Ring buffer setup and pointers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_CNTL`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`.
- Indirect buffer state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Queue/context status and signaling: `SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `PREEMPT`, and `MINOR_PTR_UPDATE`.
- Context save and diagnostics: `CSA_ADDR_LO`, `CSA_ADDR_HI`, `DUMMY_REG`, `WATERMARK`, and `RB_AQL_CNTL`.
- Mid-command capture/restart state: `MIDCMD_DATA0` through `MIDCMD_DATA8` plus `MIDCMD_CNTL`.

For `SDMA4_RLC7_*`, the chunk repeats the same register families and field layout as `RLC6`, but for the next RLC instance.

Notable field categories include:

- Enable/control bits: `RB_ENABLE`, `IB_ENABLE`, `ENABLE`, `AQL_ENABLE`, `IB_PREEMPT`, `DATA_VALID`, `ALLOW_PREEMPT`.
- Address and offset fields: `ADDR`, `OFFSET`, `SIZE`, `SKIP_COUNT`, `DATA`, and `DUMMY`.
- Endian/swap and polling controls: `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, `SWAP_ENABLE`, `F32_POLL_ENABLE`, `FREQUENCY`, and `IDLE_POLL_COUNT`.
- Context and preemption status bits: `SELECTED`, `IDLE`, `EXPIRED`, `EXCEPTION`, `CTXSW_ABLE`, `CTXSW_READY`, `PREEMPTED`, and `PREEMPT_DISABLE`.
- Doorbell and write-pointer status bits: `CAPTURED`, `BE_ERROR`, `WPTR_UPDATE_FAIL_COUNT`, and `WPTR_UPDATE_PENDING`.

## Control Flow

There is no executable control flow in this chunk. The order is declarative and mirrors the hardware register layout:

1. Finish `SDMA4_RLC5_MIDCMD_CNTL` field definitions that began before this range.
2. Define the complete `SDMA4_RLC6_*` mask/shift table from ring-buffer control through mid-command control.
3. Define the complete `SDMA4_RLC7_*` mask/shift table with the same field structure as `RLC6`.
4. Close the header guard.

Runtime sequencing is external. Driver code or generated access helpers must decide when to program ring buffer base/pointer registers, enable polling/writeback, arm doorbells, inspect status, trigger preemption, or restore mid-command state.

## State Modeled By This Chunk

The macros model hardware register state for two SDMA RLC queues or channels:

- Ring buffer state includes enablement, ring size, VMID, privilege, base address, read pointer, write pointer, pointer writeback address, polling address, and writeback timer settings.
- Indirect buffer state includes enablement, base address, current read pointer, current offset, command VMID, size, remaining sub-IB size, and switch-inside-IB behavior.
- Context scheduling state includes selected/idle/expired flags, exception encoding, context-switch ability/readiness, preempted state, and preempt-disable state.
- Doorbell state includes enable/captured bits, doorbell offset, logged backend errors, and logged data.
- Watermark state controls read and write outstanding limits.
- Context save area state is represented by low/high address fields.
- AQL state includes AQL enablement, packet size, and packet step.
- Mid-command state is represented by nine 32-bit data registers and control flags for data validity, copy mode, split state, and preemption allowance.

## Dependencies

The masks in this chunk depend on matching register address macros in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_offset.h`. For this range, the companion offset header maps:

- `mmSDMA4_RLC5_MIDCMD_CNTL` at `0x0331`, with base index `1`.
- `mmSDMA4_RLC6_RB_CNTL` through `mmSDMA4_RLC6_MIDCMD_CNTL`, spanning `0x0340` through `0x0389`, with base index `1`.
- `mmSDMA4_RLC7_RB_CNTL` through `mmSDMA4_RLC7_MIDCMD_CNTL`, spanning `0x0398` through `0x03e1`, with base index `1`.

The same symbol names also appear in broader SDMA generated headers, such as `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h` and `sdma_4_4_0_offset.h`, but those are a different generated register namespace. Cross-file analysis must keep `sdma4/sdma4_4_2_2_*` separate from `sdma/sdma_4_4_0_*`.

The chunk assumes the usual AMDGPU register access machinery outside this file: callers combine these masks/shifts with `RREG32`, `WREG32`, or generated register helpers. This header does not include those helper definitions.

## Risks And Edge Cases

- The range starts mid-register at `SDMA4_RLC5_MIDCMD_CNTL`; a complete RLC5 mid-command summary requires the preceding chunk for the comment marker and any earlier field definitions in that group.
- The range ends with a bare `#endif` for `_sdma4_4_2_2_SH_MASK_HEADER`. The opening guard and copyright/header comments are outside this chunk.
- Address-like fields have alignment encoded by their masks and shifts. For example, ring read-pointer writeback low addresses and doorbell offsets use low-bit masking; indirect-buffer base low addresses start at bit 5. Callers that pass byte addresses without applying the expected alignment can silently lose low bits.
- Many `*_HI` fields are full 32-bit masks, while `RB_BASE_HI` is limited to `0x00FFFFFFL`. Treating all high-address fields as equivalent may misprogram the effective address.
- `CONTEXT_STATUS__EXCEPTION_MASK` spans bits `0x4` through `0x6`; it is not a single flag. Code must extract and decode the field rather than treat it as boolean if exception reason matters.
- Doorbell and pointer-polling fields describe hardware handshakes. This header does not provide ordering, flushing, or polling rules for `CAPTURED`, `WPTR_UPDATE_PENDING`, `RPTR_WB_IDLE`, or writeback timer behavior.
- `MIDCMD_DATA0..8` are opaque 32-bit payload fields. Their packet-specific interpretation is not recoverable from this chunk.
- `DUMMY_REG` is a full-width scratch/debug-looking register; generated masks do not prove it is safe for arbitrary runtime use.

## Unresolved Cross-Chunk References

- `SDMA4_RLC5_MIDCMD_CNTL` begins before line 2571; this chunk only contains the final field definitions for that register.
- Earlier chunks define `RLC0` through `RLC5` register groups. The strong repetition suggests `RLC6` and `RLC7` should be compared against those earlier groups for generated consistency, but this chunk alone cannot prove all instances are identical.
- The semantic values for multi-bit fields such as `RB_SIZE`, `RPTR_WRITEBACK_TIMER`, `FREQUENCY`, `IDLE_POLL_COUNT`, `CMD_VMID`, `EXCEPTION`, `RD_OUTSTANDING`, `WR_OUTSTANDING`, `AQL_PACKET_SIZE`, `PACKET_STEP`, `COPY_MODE`, and `SPLIT_STATE` are not enumerated here.
- The companion offset header gives MMIO addresses, but no runtime programming order. Setup/teardown sequencing for ring buffers, IB execution, doorbell enablement, polling writeback, AQL mode, context save area, and preemption must be resolved in driver code or hardware documentation.
- Any generated-file provenance and regeneration tooling for `sdma4_4_2_2_sh_mask.h` is outside this chunk.
