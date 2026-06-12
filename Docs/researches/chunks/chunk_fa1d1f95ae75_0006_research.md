# Chunk Research: chunk_fa1d1f95ae75_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 12217-14602

## Scope

This chunk is a generated AMD GC 11.0.3 shift/mask header segment. It contains only C preprocessor constants and register-heading comments; there are no functions, structs, enums, runtime branches, or storage definitions.

The range starts cleanly at the `RMI_SCOREBOARD_CNTL` heading and runs through RMI scoreboard/crossbar/spare fields, PMM/GCR fields, UTCL1 fields, GCVM shared and L2 page-fault/virtual-context fields, ATC L2 fields, TLB/translation-assist fields, and the beginning of GCVM invalidate-engine address-range fields. The range ends at the heading `GCVM_INVALIDATE_ENG2_ADDR_RANGE_LO32`; the shift/mask macros for that register begin after this chunk.

The visible API surface is 2,170 `#define` directives: 1,085 `__SHIFT` macros and 1,085 `_MASK` macros, grouped under 200 visible comment headings. The largest namespace in this slice is `GCVM` with 1,542 macros, followed by `RMI`, `GCMC`, `UTCL1`, `GC_ATC`, `GCUTC`, `PMM`, `GCUTCL2`, `GCVML2`, `GCR`, `CC`, and `GCL2TLB`.

## APIs And Data Defined

- Each field is exported through generated macro pairs named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These macros describe bit positions and masks for GC 11.0.3 registers. They are field definitions, not register addresses; offsets and base indices are supplied by the matching generated offset header.
- RMI definitions cover render-backend flush scoreboarding, VMID invalidation progress/done state, RB running and snapshot counters, crossbar arbiter mode/weights/stall timers, RMI clock control, UTCL1 fault/retry/PRT status, RB-to-GLX client-ID mapping, XNACK-per-VMID bits, spare/debug/no-fill controls, and CC/RMI redundancy mask fields.
- `GCR_PIO_CNTL` and `GCR_PIO_DATA` define an indirect PIO-style control/data path with index, done/reset, response tag, response done, ready, and 32-bit data fields.
- PMM fields expose PMM disable, ABIT force/timer flush controls, interrupt priority/disable/pending state, flush progress/done/error state, timer-running state, and CDC in-progress status.
- UTCL1 fields expose cache/client bypasses, forced invalidation, page-size encodings, ALOG mode/filter/interrupt/clean/idle controls, and status bits for hit-path, miss-handler, invalidation, pending UTCL2 request/return, XNACK return, and range invalidation.
- GCMC/GCUTCL2 shared VM fields cover MMIO base/limit/enable, VGA hole, top-of-DRAM/TOM2, framebuffer offset and locations, default system aperture address, steering, PF/VF virtualization reset and active function ID, cacheable DRAM/local sysmem/local FB apertures, APT controls, local FB lock, memory light-sleep timing, clock-gating overrides, harvest bypass groups, group return-fault status, and no-allocate controls.
- GCVM L2 page-fault decoder fields define L2 cache enable/fragment/endian/cache-size/update modes, invalidate controls, busy/parity/fault status, dummy-page fault controls and addresses, protection-fault controls/status/address/default-address registers, identity aperture/physical-offset registers, bank select/reserved client-ID controls, cache parity injection/checking, PTE cache dump control/readback, walker throttle/fetch limits, credit-safety registers, and GCR client controls.
- GC ATC L2 fields define translation request counts, cache invalidate mode, default-page behavior, fragment sizes, bank selection, cached VA/PA dump data, status/parity info, clock-gating/memory light-sleep controls, and SDP port clock-enable/receive fields.
- GCL2TLB and GCUTC fields cover TLB status plus GPUVA/VMID translation-assist request and response registers, including address fragments, VMID/VFID/VF/GPA flags, permissions, client ID, request, response permissions, fragment size, snoop/SPA/IO/TMZ/no-PTE/MTYPE/MEMLOG/NACK/no-allocate, and ACK.
- GCVM virtual-context fields define `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL`, each with the same layout for context enable, page-table depth/block size, retry controls, and protection-fault interrupt/default behavior for range, dummy page, PDE0, valid, read, write, execute, and secure faults.
- GCVM invalidate-engine fields define context-disable bits for contexts 0-15, semaphore registers for engines 0-17, request registers for engines 0-17, ack registers for engines 0-17, and complete address-range LO/HI field pairs for engines 0 and 1.

## Control Flow

There is no executable control flow in this chunk. The generated text order is the only local structure:

1. Comment headings identify a register or address block.
2. Shift macros for that register appear first.
3. Mask macros for the same fields follow.
4. Repeated hardware instances use duplicated macro schemas with numbered register prefixes, such as `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL` and `GCVM_INVALIDATE_ENG0_REQ` through `GCVM_INVALIDATE_ENG17_REQ`.

The consuming control flow lives outside this header. Typical AMDGPU code includes this shift/mask header with `gc_11_0_3_offset.h`, then uses token-pasting register helpers to read, write, update, or poll individual bitfields.

## State And Data Effects

This chunk has no mutable software state. Its compile-time state is the set of global preprocessor symbols it adds to each translation unit that includes it.

When used by callers, these constants can affect substantial GPU hardware state:

- RMI flush and VMID-invalidation scoreboard behavior, including progress/done flags and forced-completion timer settings.
- Crossbar arbitration and RMI clock-gating behavior.
- GCR PIO request/response state and PMM flush/timer/interrupt state.
- UTCL1 cache bypass, forced invalidation, page-size, activity-log, and busy/XNACK status handling.
- GCVM/GCMC memory aperture layout, framebuffer aperture, system aperture, VF/PF virtualization state, and no-allocate behavior.
- GCVM L2 cache, page-table walker, protection-fault, parity, invalidation, PTE cache dump, identity mapping, and credit-safety behavior.
- Per-context page-table and protection-fault policy for VM contexts 0-15.
- Invalidate-engine semaphore, request, ack, and address-range programming for VMID/page-table invalidations.

Many fields are status-only or diagnostic by name, but the header does not encode access permissions, reset values, write-one-to-clear behavior, or sequencing rules. Those contracts must come from hardware documentation or the calling driver logic.

## Dependencies

- The matching offset/base-index definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`; this chunk cannot identify absolute MMIO addresses by itself.
- Direct consumers visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c`, all of which include `gc/gc_11_0_3_sh_mask.h`.
- AMDGPU register helper macros outside this chunk must combine register offsets, base indices, shifts, and masks correctly. This file only supplies field positions.
- The generated symbol spelling is part of the API. Token-pasting users depend on exact register names, field names, the `__SHIFT` suffix, and the `_MASK` suffix.
- Semantic interpretation of multibit fields such as flush type, page-table depth, page-table block size, fragment size, VMID/VFID, protection-fault policy, MTYPE, NACK, cache modes, and bank/cache/assoc selectors is not defined in this slice.

## Risks And Invariants

- Shift/mask pairs must remain coherent. A wrong shift or mask can compile cleanly while causing read-modify-write helpers to corrupt adjacent hardware fields.
- The chunk ends on a register heading only: `GCVM_INVALIDATE_ENG2_ADDR_RANGE_LO32` has no field macros in this range. Any completeness check for invalidate-engine address-range support must continue into the next chunk.
- Repeated GCVM context and invalidate-engine schemas are highly copy-patterned. A single generator drift in one context or engine could look syntactically valid but alter one VM context or invalidate engine differently from its peers.
- Context fault-control fields are security and stability sensitive. Incorrect default-vs-interrupt settings for read, write, execute, secure, valid, range, dummy-page, or PDE0 faults can change whether faults are surfaced, retried, or mapped to defaults.
- Invalidation request fields are ordering-sensitive in consumers. Misusing `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, L1/L2/PDE invalidation bits, `CLEAR_PROTECTION_FAULT_STATUS_ADDR`, or `INVALIDATE_4K_PAGES_ONLY` can leave stale translations or clear/report faults unexpectedly.
- Address-aperture and framebuffer-location fields are broad masks over physical/logical address fragments. Wrong shifts or units in callers can remap GPU memory windows even though the macro use compiles.
- Reserved fields appear in several registers, such as PMM and UTCL1 controls/status. Callers should preserve reserved bits unless an external hardware contract says otherwise.
- Several fields have side-effect-like names such as force flush, reset, force invalidate, force parity mismatch, cache dump enable, semaphore, update, request, and ack. The generated header does not protect callers from writing them at unsafe times.

## Unresolved Cross-Chunk References

- Lines before 12217 contain earlier RMI formatter fields and the surrounding file header/include guard. This chunk starts at a complete `RMI_SCOREBOARD_CNTL` block but not at the beginning of the generated header.
- Lines after 14602 contain the field macros for `GCVM_INVALIDATE_ENG2_ADDR_RANGE_LO32`, the remaining invalidate-engine address-range registers, and any later GC 11.0.3 field definitions.
- Register offsets, base indices, and address-block base addresses are outside this shift/mask chunk.
- Call sites that decide which fields are read, written, updated, or polled are outside this chunk, primarily in AMDGPU GC/GFXHUB/IMU code for GC 11.0.3.
- Legal values, reset defaults, access permissions, write side effects, and required programming sequences for the hardware fields are not recoverable from these macros alone.
