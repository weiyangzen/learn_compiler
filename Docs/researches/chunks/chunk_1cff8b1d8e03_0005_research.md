# Chunk Research: chunk_1cff8b1d8e03_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 10049-12533

## Scope

This chunk is a macro-only slice of the generated AMD GC 12.0.0 register field header. It defines `__SHIFT` and `_MASK` constants for a large set of GPU virtual memory, UTCL2/L2 performance, IOMMU, and command processor registers. There are no functions, structs, enums, storage objects, or executable statements in this range.

The range starts cleanly at `GCVM_INVALIDATE_ENG4_SEM` and continues through the first four `CP_DDID_CNTL` shift definitions. It contains 2,120 visible `#define` directives. The final register block is split: `CP_DDID_CNTL` starts here, but its remaining shift fields and all masks continue after line 12533.

## APIs And Constants Defined

- `GCVM_INVALIDATE_ENG4_SEM` through `GCVM_INVALIDATE_ENG17_SEM`: one-bit semaphore fields for GCVM invalidation engines 4-17. Engines 0-3 are defined immediately before this chunk.
- `GCVM_INVALIDATE_ENG0_REQ` through `GCVM_INVALIDATE_ENG17_REQ`: repeated request bitfields for per-VMID invalidation (`PER_VMID_INVALIDATE_REQ`, bits 0-15), `FLUSH_TYPE`, L2 PTE/PDE invalidation, L1 PTE invalidation, protection-fault-address clearing, request logging, and 4K-only invalidation.
- `GCVM_INVALIDATE_ENG0_ACK` through `GCVM_INVALIDATE_ENG17_ACK`: acknowledgement masks exposing per-VMID invalidation completion bits.
- `GCVM_INVALIDATE_ENG0_ADDR_RANGE_*` through `GCVM_INVALIDATE_ENG17_ADDR_RANGE_*`: low/high 32-bit logical page number ranges for address-scoped invalidations.
- `GCVM_CONTEXT0_PAGE_TABLE_*` through `GCVM_CONTEXT15_PAGE_TABLE_*`: per-context page-table base, start, and end address field masks. Base registers expose 64-bit page-directory-entry halves; start/end registers expose 32 low logical-page bits plus a 4-bit high field.
- `GCVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and `GCVM_L2_CONTEXT0..15_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES`: small-page fragment size, big-page fragment size, and bank-select fields for global and per-context L2 PTE cache behavior.
- `GCVML2_PERFCOUNTER2_*`, `GCMC_VM_L2_PERFCOUNTER*`, and `GCUTCL2_PERFCOUNTER*`: low/high counter value fields plus select, mode, enable, clear, start/stop trigger, and result-control masks for VM/L2 and UTCL2 performance counters.
- `GCUTCL2_TRANSLATION_BYPASS_BY_VMID`, `GCVM_IOMMU_*`, `GCUTC_*`, and `GCUTCL2_COMP_EN_OVERRIDES`: masks controlling VMID translation bypass/GPA mode, GPU-host translation, IOMMU enable/performance optimization, translation-fault default physical page behavior, and compression override bits.
- `CP_*`, `CPC_*`, `CPG_*`, and `CPF_*` command-processor fields: CU-mask address/control, wait-time tuning, interrupt info, virtualization status, PASID, graphics error reporting, UTCL1 controls/errors, ring-buffer base/control/read/write pointers, interrupt enable/status registers, priorities, fatal error bits, doorbell ranges, debug controls, F32 interrupt sources, power/ECC/EDC controls, queue selection, program-counter/interrupt-routine starts, context limits, VMID reset/preempt/status, suspend/resume state save controls, and DDID base/control fields.

These macros are part of the public-ish internal register interface used by AMDGPU driver code after including the matching GC 12.0.0 offset header. The naming convention is consistent: `<REGISTER>__<FIELD>__SHIFT` gives the bit position and `<REGISTER>__<FIELD>_MASK` gives the already-shifted field mask.

## Control Flow

There is no control flow inside the chunk. Runtime behavior occurs only in consumers that combine these masks with MMIO register addresses from sibling offset headers and write/read registers through AMDGPU helper macros such as `RREG32`, `WREG32`, `SOC15_REG_OFFSET`, or generated register-access wrappers.

The implied control flows are hardware programming sequences:

- GCVM invalidation users acquire/select an invalidation engine, program optional address-range registers, set request bits for one or more VMIDs and cache levels, then poll/read acknowledgement fields.
- VM-context setup writes page-table base/start/end fields for one of 16 contexts, so the start/end high masks define a 36-bit logical-page boundary contract.
- Performance-monitor setup selects events, modes, start/stop triggers, and clear/enable bits, then reads low/high counter result registers.
- IOMMU and translation-fault controls define how GPU virtual addresses interact with host/IOMMU translation and default fault pages.
- CP/CPC setup configures ring buffers, queue VMIDs, doorbell ranges, interrupt enables, debug gating, scheduler/priority waits, preemption, suspend/resume, and DDID buffers.

## State And Data Effects

The macros themselves hold no state and have no side effects. They describe bit-level contracts for stateful GPU registers. If consumed correctly, they affect hardware-visible state in these areas:

- VM/TLB state: invalidation semaphores, requests, acknowledgements, address ranges, context page tables, VMID reset/preempt/status, and translation bypass controls.
- Memory translation and fault handling: IOMMU enable flags, GPU-host translation enable, translation assist, default fault physical page fields, UTCL1 invalidation/drop/XNACK behavior, and permission/snoop override bits.
- Performance instrumentation: event selection, compare modes, trigger routing, counter clearing/enabling, result selection, and low/high counter reads.
- Command processor queue execution: ring-buffer addresses and sizes, read/write pointers, writeback address alignment, doorbell ranges, VMID assignment, queue index selection, priorities, process quantum, wait times, and polling controls.
- Interrupt and error reporting: CP/CPC/ME pipe interrupt enables and statuses, F32 interrupt source bits, fatal error controls, ECC first-occurrence metadata, EDC mode, and graphics/UTCL1 error flags.
- Power/debug controls: command processor clock halt bits, debug bus selection, packet/predicate/filter disables, data poisoning interrupt disables, RAM clock-gating overrides, and pipeline/reset disable fields.

## Dependencies

- The header guard `_gc_12_0_0_SH_MASK_HEADER` starts before this chunk. This chunk depends on the surrounding header context but introduces no new includes.
- Register addresses are not in this file. Consumers need the matching GC 12.0.0 offset header, typically `gc_12_0_0_offset.h`, for `mm...` register addresses and base indices.
- Reset/default values are likewise outside this chunk, in generated default headers for the ASIC generation.
- The macros are intended for AMDGPU DRM driver code under `sources/linux/drivers/gpu/drm/amd`, especially GC/GFX, VM, ring, interrupt, and performance-counter paths.
- The bitfield values depend on the hardware register specification that generated this file. There is no local type checking or validation tying a mask to its matching register address.

## Risks And Invariants

- This is generated register metadata. Manual edits are high risk because a wrong shift or mask silently programs the wrong hardware bit.
- Repeated register families must remain index-consistent. The `GCVM_INVALIDATE_ENGn_*` blocks repeat for engines 0-17, while context page-table and fragment-size blocks repeat for contexts 0-15. Missing or shifted entries would break code that derives behavior by engine/context number.
- Request and status fields are not interchangeable even when bit positions match. For example `*_INT_CNTL` fields enable interrupt sources while `*_INT_STATUS` fields report them; using the wrong macro family can turn status tests into writes or vice versa.
- Many masks encode alignment requirements: address fields shifted by 2, 6, or 12 imply 4-byte, 64-byte, or 4 KiB granularity. Consumers must preserve low bits rather than forcing arbitrary byte addresses through these masks.
- Full-width masks such as `0xFFFFFFFFL` are stored with a long suffix. On unusual C data-model assumptions, careless casts or signed intermediate expressions could matter; normal kernel code uses unsigned register values.
- Several CP debug and control fields are disable/override bits. A write that sets a mask by name without respecting polarity can disable packet filtering, interrupt handling, clock gating, or hardware detection.
- The chunk boundary at line 12533 splits `CP_DDID_CNTL`. A parser or summarizer must not treat the visible `CP_DDID_CNTL` fields as the complete register definition.

## Unresolved Cross-Chunk References

- `GCVM_INVALIDATE_ENG0_SEM` through `GCVM_INVALIDATE_ENG3_SEM` are immediately before this chunk, so the full semaphore family is cross-chunk.
- The rest of `CP_DDID_CNTL`, including `VMID_SEL`, `POLICY`, `MODE`, `ENABLE`, and every mask for that register, is after this chunk.
- The matching register offsets, base-index macros, and reset defaults are outside this file range.
- The hardware sequences that consume these masks are in AMDGPU source files outside this chunk; this slice does not show which fields are actively used for GC 12.0.0 initialization, VM invalidation, interrupt handling, or queue setup.
- The register-generation source or ASIC XML/IP description is not visible here, so field meanings beyond their names and bit positions remain inferred from macro names.
