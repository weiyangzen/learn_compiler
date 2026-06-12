# Chunk Research: chunk_46f1e11e772d_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`  
Line range: 1-2559

## Scope

This chunk is the opening slice of an AMDGPU generated register field header for GC 12.0.0. It contains the copyright/license block, include guard `_gc_12_0_0_SH_MASK_HEADER`, and `#define` constants for SDMA0 register field shifts and masks under the `gc_gfx_cpwd_sdma0_sdmadec` address block. The range is entirely preprocessor data: there are no C functions, structs, enums, inline helpers, or runtime statements.

The covered register groups include SDMA0 engine-level control/status, cache/clock/power/error/logging controls, UTCL1 page/invalidation/XNACK fields, relaxed ordering and queue/global scheduling fields, and per-queue register layouts. Full per-queue blocks are visible for queues 0 through 6. Queue 7 starts in this chunk but is cut off at `SDMA0_QUEUE7_IB_OFFSET__OFFSET__SHIFT` on line 2559.

## APIs And Entry Points

- Public API surface is a macro namespace consumed by AMDGPU C code and generated register helpers. Each register field normally has a pair:
  - `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
  - `<REGISTER>__<FIELD>_MASK` gives the unshifted 32-bit field mask as a hex literal with `L` suffix.
- The header is guarded by `_gc_12_0_0_SH_MASK_HEADER`, so inclusion is idempotent and has no runtime initialization cost.
- The macros are designed to pair with register address definitions from neighboring GC 12.0.0 ASIC headers and with driver helpers that compose or extract fields by masking and shifting.
- The slice declares roughly balanced shift/mask data for 32-bit MMIO registers. Within lines 1-2559 there are 2,116 `#define` lines: 1,058 shift constants and 1,057 mask constants, with the one-macro imbalance caused by the chunk ending before the queue 7 IB offset mask on line 2560.

## Control Flow

There is no executable control flow. The only compile-time flow is the include guard:

1. The preprocessor tests `_gc_12_0_0_SH_MASK_HEADER`.
2. If unset, it defines the guard and exposes the register field macros.
3. Consumers include the file and use these macros in their own register programming paths.

Logical hardware programming flow implied by the macro groups is:

- Engine setup uses global SDMA0 controls such as `SDMA0_CNTL`, `SDMA0_POWER_CNTL`, `SDMA0_CNTL1`, `SDMA0_CACHE_CNTL`, `SDMA0_CHICKEN_BITS`, `SDMA0_CHICKEN_BITS_2`, `SDMA0_DCC_CNTL`, and clock-gating controls.
- Firmware/version/status inspection uses `SDMA0_UCODE_REV`, timestamp registers, `SDMA0_STATUS_REG`, `SDMA0_STATUS1_REG`, `SDMA0_STATUS2_REG`, `SDMA0_STATUS3_REG`, `SDMA0_STATUS4_REG`, `SDMA0_STATUS5_REG`, `SDMA0_STATUS6_REG`, `SDMA0_STATUS7_REG`, and `SDMA0_STATUS8_REG`.
- Virtual memory and fault paths use UTCL1 controls, page setup, invalidation registers, XNACK fault capture registers, invalid address registers, GPU IOV violation logs, and TLBI/GCR controls.
- Queue setup uses repeated queue register layouts for ring buffer base/read/write pointers, IB controls, doorbells, CSA/MQD addresses, scheduling, AQL, preemption, context switch status, mid-command save/restore data, dequeue requests, and context status.

## State And Data

- This file defines no storage. All state represented here is hardware state encoded as bit fields in SDMA0 MMIO registers.
- Engine-wide state includes traps and interrupts, byte swapping, mid-command preemption, page fault/retry/null interrupts, performance counter enable, frozen/preempt state, process/global scheduling quanta, watchdog timers, queue status summaries, EDC/ECC enable/status, atomic controls, DCC policy, and clock-gating status.
- UTCL1 state covers redo/page wait delays, response mode, invalidation forcing, execute-permission controls, L2 request credits, FIFO watermarks, XNACK timeout, faulting addresses and VMIDs, and invalidation metadata such as fragment size, VMID range, tags, and invalidation type.
- Status and error reporting state covers command idle/full flags, CE FIFO empty/full flags, MCU stack overflow, previous VM command, exception/TLBI/GCR/invreq idle flags, SR-IOV command execution status, XNACK fault/null/timeout flags, GPU IOV violation address/VF/VFID fields, invalid address source, ECC source flags, and queue reset requests.
- Repeated per-queue state for queues 0-6 includes:
  - `RB_CNTL`, base, read pointer, write pointer, and writeback address fields.
  - `IB_CNTL`, IB read pointer, offset, base, and size fields.
  - Doorbell enable/capture/log/offset fields.
  - CSA address, schedule control, IB remaining size, preempt trigger, dummy register, WPTR poll address, AQL control, minor pointer update, context switch status, mid-command control/data, wait threshold, MQD base/control, dequeue request, and context status.
- Queue 7 state visible here includes `RB_CNTL`, RB base/RPTR/WPTR/RPTR writeback address fields, `IB_CNTL`, `IB_RPTR`, and the shift half of `IB_OFFSET`.

## Dependencies

- Depends on the C preprocessor and conventional AMDGPU register macro usage. No Linux kernel headers are directly included in this slice.
- Semantically depends on companion GC 12.0.0 register address headers, especially files that define the corresponding register offsets for the `SDMA0_*` names.
- Consumers depend on consistent naming between register address macros and these field macros. A typical use is read-modify-write construction using `FIELD_MASK` and `FIELD__SHIFT`.
- The values depend on AMD GC 12.0.0 hardware specifications or generated ASIC register database output. The header itself provides no validation that fields are writable, read-only, write-one-to-clear, privileged, or queue-specific.

## Risks And Edge Cases

- This is generated hardware contract data. Manual edits risk desynchronizing masks from hardware specs, generated address headers, or firmware expectations.
- Some field names include reserved regions. Consumers should avoid setting reserved bits even when masks are present unless the relevant hardware programming guide requires it.
- All masks are 32-bit-looking literals with an `L` suffix. On Linux-supported C ABIs this is expected, but consumers should still treat them as register-width constants and avoid sign-sensitive arithmetic with high-bit masks such as `0x80000000L`.
- Field extraction requires both mask and shift. Using only the mask, or shifting before masking incorrectly, can silently program adjacent fields.
- Several fields represent addresses with low alignment bits omitted, for example fields with shift `0x2` and masks ending in `...FFFCL`. Callers must supply aligned addresses in the expected register encoding.
- Queue blocks are highly repetitive. Copy/paste or table-driven code can accidentally mix queue N register addresses with queue M masks if names are assembled incorrectly.
- Status fields describe asynchronous hardware state. Polling code using these masks must account for concurrent queue activity, firmware execution, interrupts, page faults, and SR-IOV interactions.
- Fault and XNACK capture registers split address/state across low/high registers. Reading only one half can produce incomplete or stale diagnostics if hardware updates between reads.
- The chunk boundary splits a macro pair: `SDMA0_QUEUE7_IB_OFFSET__OFFSET__SHIFT` is present at line 2559, while its `_MASK` partner starts at line 2560 outside this chunk.

## Unresolved Cross-Chunk References

- The `SDMA0_QUEUE7_IB_OFFSET__OFFSET_MASK` definition is immediately outside the requested line range on line 2560.
- The rest of the queue 7 block continues after this chunk, including queue 7 IB base/size, doorbell, CSA, schedule, AQL, context switch, mid-command, MQD, dequeue, and context status fields.
- Later chunks likely continue with additional SDMA0 queue or engine registers and eventually close the include guard; this chunk does not show the final `#endif`.
- Companion address headers and driver call sites are needed to determine which fields are actively programmed, which are read-only diagnostics, and which masks are used only by generated tooling.
