# Chunk Research: chunk_2d58671b4fea_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 39895-42484

## Scope

This chunk is a generated-style AMD GC 10.3 register field header segment. It contains preprocessor constants only: `__SHIFT` and `_MASK` macros for SDMA2 queue registers and the beginning of the SDMA3 decoder/register block. There are no C functions, structs, enums, runtime branches, or executable statements in this line range.

The slice starts immediately after the `SDMA2_PAGE_IB_CNTL` masks and therefore begins with `SDMA2_PAGE_IB_RPTR`. It ends inside the `SDMA3_QUEUE_RESET_REQ` definition set, after the reset field shifts and masks but before the following `SDMA3_GFX_RB_CNTL` block.

## APIs And Register Surfaces

The API surface is the macro namespace exported by this header to AMDGPU driver code that programs or decodes GC 10.3 SDMA registers. Each register field is exposed as a bit shift macro and a mask macro with names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk contains 2,124 `#define` entries: 1,064 shift definitions and 1,060 mask definitions. The apparent four-definition imbalance is caused by the chunk starting after the shift definitions for `SDMA2_PAGE_IB_CNTL`, while its masks are visible at the top of this range.

Major register groups in this chunk:

- `SDMA2_PAGE_*`: page queue indirect buffer, context status, doorbell, watermark, context save address, preemption, write-pointer polling, AQL, minor pointer update, and mid-command state fields.
- `SDMA2_RLC0_*` through `SDMA2_RLC7_*`: eight repeated RLC queue register banks. Each bank exposes ring-buffer control/base/read pointer/write pointer fields, read-pointer writeback address fields, IB control/base/size fields, queue status, doorbell, watermark, context save address, preempt, AQL, minor pointer update, and `MIDCMD_DATA0` through `MIDCMD_DATA10` plus `MIDCMD_CNTL`.
- `SDMA3_*`: the start of the `gc_sdma3_sdma3dec` address block. It includes top-level decoder, timestamp, power/context, clock, control, chicken bits, address config, status, burst, HBM page, checksum, freeze, quantum, EDC, ID/version, atomic, UTCL1, relaxed ordering, physical address, error log, dummy, credit, AQL status, TLB/GCR, tiling, interrupt, hole address, clock gating, scratch RAM, timestamp control, queue status, and queue reset request fields.

Important repeated field families:

- Ring-buffer control fields: `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, `RPTR_WRITEBACK_TIMER`, `RB_PRIV`, `RB_VMID`, and `RPTR_WB_IDLE`.
- Ring-buffer pointer/address fields: `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`.
- Indirect-buffer fields: `IB_ENABLE`, `IB_SWAP_ENABLE`, `SWITCH_INSIDE_IB`, `CMD_VMID`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, and `IB_SIZE`.
- Queue state fields: context status flags such as `SELECTED`, `IDLE`, `EXPIRED`, `EXCEPTION`, `CTXSW_ABLE`, `CTXSW_READY`, `PREEMPTED`, and `PREEMPT_DISABLE`.
- Doorbell fields: `ENABLE`, `CAPTURED`, doorbell `OFFSET`, and doorbell log `BE_ERROR`/`DATA`.
- Mid-command preemption fields: `MIDCMD_DATA0` to `MIDCMD_DATA10` plus `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.
- SDMA3 status/diagnostic fields: multiple idle/outstanding/error/XNACK indicators in `STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, and `STATUS5_REG`.
- UTCL1 fields: invalidation, XNACK, timeout, page, read status, write status, and watermarks.

## Control Flow

There is no executable control flow in this chunk. The only ordering is textual:

1. Finish the SDMA2 page queue macro block that began in the previous chunk.
2. Define eight near-identical SDMA2 RLC queue macro blocks for RLC0 through RLC7.
3. Start the SDMA3 decoder block at the `// addressBlock: gc_sdma3_sdma3dec` marker.
4. Define SDMA3 global/control/status/register-field macros through `SDMA3_QUEUE_RESET_REQ`.

Any runtime sequencing, register programming order, polling loops, or interrupt handling behavior is outside this header and must be inferred from consumers in the AMDGPU driver, not from this chunk.

## State

This header does not own runtime state, but its macros describe hardware state fields that driver code can read or write through MMIO/register access helpers.

State represented by the SDMA2 queue fields includes:

- Queue enablement and sizing.
- RB base addresses, RPTR/WPTR offsets, and RPTR writeback locations.
- IB enablement, base, size, offset, and active read pointer.
- Doorbell enable/capture state and doorbell offset/log data.
- Context status and preemption state.
- Context save area addresses.
- AQL enablement, packet sizing, packet step, overlap, and mid-command preemption data restore controls.
- Mid-command data payload and validity/control bits.

State represented by the SDMA3 fields includes:

- Global timestamp, page-gating/power context, clock controls, freeze controls, and engine control bits.
- Address swizzling/configuration fields, including regular and readback address config.
- Status and idle/outstanding indicators across command, memory, VM, UTCL1, GCR/TLBI, SR-IOV, and queue sources.
- EDC counters and clear controls.
- Atomic pre-op and UTCL1 cache/TLB/invalidation/XNACK behavior.
- Relaxed-ordering lookup table entries.
- Physical address, error log, dummy/public scratch, credit, AQL status, tiling, interrupt, hole address, scratch RAM, timestamp capture, active queue, and reset-request fields.

## Dependencies

The direct dependency is the surrounding generated register header contract: consumers must pair these `*_MASK` and `*__SHIFT` constants with register address definitions from related GC 10.3 headers, typically the same ASIC register family. This chunk does not include those addresses.

External dependencies implied by these macros include:

- AMDGPU SDMA initialization and queue-management code that configures SDMA2/SDMA3 rings, doorbells, polling addresses, and IB/AQL behavior.
- MMIO/register access helpers that apply masks and shifts when reading or writing fields.
- Hardware documentation or generator metadata that defines valid bit positions and reset semantics for GC 10.3 SDMA blocks.
- Previous and next chunks of this same file for complete register-field coverage around the chunk boundaries.

## Risks

- Bitfield correctness is critical. A wrong shift or mask can silently program the wrong hardware field, corrupt adjacent fields, or misdecode status.
- The SDMA2 RLC0-RLC7 blocks are highly repetitive. Manual edits are risky because one queue bank can diverge from the others without an obvious compile-time failure.
- Some masks cover multi-bit status values rather than booleans, for example exception, XNACK, active queue, and command/status fields. Consumers must shift and interpret the masked value correctly.
- Address fields have alignment-implied low-bit omissions, such as `ADDR__SHIFT` values of `0x2`, `0x5`, or `0xc`; callers must not treat the masked value as a raw byte address without respecting the field encoding.
- Several fields are control or reset related (`PREEMPT`, `FREEZE`, `QUEUE_RESET_REQ`, power/clock controls). Incorrect writes can hang queues or disrupt engine state.
- The file appears generated; hand modifications could be overwritten by regeneration or create mismatch with the register address header.

## Unresolved Cross-Chunk References

- The line range begins after the `SDMA2_PAGE_IB_CNTL__*__SHIFT` definitions. The visible `SDMA2_PAGE_IB_CNTL__IB_ENABLE_MASK`, `IB_SWAP_ENABLE_MASK`, `SWITCH_INSIDE_IB_MASK`, and `CMD_VMID_MASK` entries depend on shift definitions in the preceding chunk.
- The broader `SDMA2_PAGE_*` block begins before this chunk with ring-buffer control/base/pointer and write-pointer polling control fields. Those fields are needed for a complete page queue report.
- The `SDMA3_QUEUE_RESET_REQ` block continues from line 42479 and is complete for reset request masks within this chunk, but the next register block, `SDMA3_GFX_RB_CNTL`, begins immediately after the chunk. Any discussion of SDMA3 GFX ring setup belongs to the next chunk.
- Register address macros, reset values, enum values, and consumer call sites are not present in this chunk; cross-file research is required to connect these masks to actual MMIO offsets and runtime driver paths.
