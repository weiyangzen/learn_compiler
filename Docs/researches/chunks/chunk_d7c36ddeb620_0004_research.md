# Chunk Research: chunk_d7c36ddeb620_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 7373-9768

## Scope

This chunk is a middle slice of the generated GC 11.5.0 shift/mask header. It contains preprocessor constants for graphics client, RMI/UTCL1, GCMC, GCVM L2, ATC L2, L2 TLB, VM context, and VM invalidation register fields.

The range is data-only C preprocessor content. It defines `*_SHIFT` bit positions and `*_MASK` bit masks for use with AMDGPU register field helpers. It has no structs, enums, functions, inline helpers, executable statements, or include directives. The chunk starts in the middle of `RMI_UTCL1_CNTL1` and ends in the middle of the `GCVM_INVALIDATE_ENG*_ADDR_RANGE_*` series.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The macros describe bit layouts for 32-bit GC/MMIO registers. Consumers use them through helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15_PREREG`, and direct mask composition.
- Visible register families include:
- `RMI_*`: UTCL1 controls, RMI formatter controls, scoreboard control/status, crossbar and demux arbitration, clock control, GLX client-id maps, spare/override bits, and RMI redundancy repair controls.
- `GCR_PIO_*`: graphics cache request PIO control/data fields for data index, reset/done state, response tag, and readiness.
- `UTCL1_*`: UTCL1 bypass controls, forced invalidation bits, page-size fields, hash/bank/way selection, allocation logging, and UTCL1 busy/XNACK status.
- `GCMC_VM_*` and `GCMC_SHARED_*`: NB MMIO base/limit, PCI and TOM controls, framebuffer offset, aperture/default addresses, virtualization reset, active function id, VA 1TB VMID selection, no-allocate policy, FB/AGP/system aperture ranges, and L1 TLB control.
- `GCVM_L2_*` and `GCVML2_*`: L2 cache enable/fragment/cache-mode controls, L2 invalidate controls, L2 status/parity indicators, dummy-page fault registers, protection fault control/status/address/default-address fields, identity aperture fields, cache partition/bank selection, throttling, cache dump, credit-safety update bits, and GCR integration.
- `GC_ATC_L2_*`: ATC L2 translation request sizing, bank/cache update controls, cache data readout fields, fragment sizes, invalidation delay, ATS credit, status/parity info, clock/power control, and SDP port clock-enable fields.
- `GCL2TLB_*` and `GCUTC_GPUVA_VMID_TRANSLATION_ASSIST_*`: L2 TLB status and GPUVA/VMID translation-assist request/response fields for address, VMID/VFID, permissions, client id, request/ack, PTE attributes, NACK, and allocation hints.
- `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL`: sixteen repeated VM context control field sets for context enable, page-table depth/block size, retry behavior, and interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute protection faults.
- `GCVM_CONTEXTS_DISABLE`: one disable bit per context 0-15.
- `GCVM_INVALIDATE_ENG0_*` through `GCVM_INVALIDATE_ENG17_*`: repeated semaphore, request, and acknowledgement field sets for 18 invalidation engines, plus the first address range low/high fields for engines 0-7 visible in this chunk.

Notable repeated layouts:

- `GCVM_CONTEXTn_CNTL` uses the same field layout for all contexts 0-15.
- `GCVM_INVALIDATE_ENGn_REQ` uses the same request layout for engines 0-17: `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, L2 PTE/PDE invalidation bits, L1 PTE invalidation, protection-fault clear, and 4K-only invalidation.
- `GCVM_INVALIDATE_ENGn_ACK` uses the same acknowledgement layout for engines 0-17: `PER_VMID_INVALIDATE_ACK` plus `SEMAPHORE`.
- `GCVM_INVALIDATE_ENGn_ADDR_RANGE_LO32/HI32` uses the same address-range layout, but only engines 0-7 begin in this chunk and engine 7 is incomplete at the end boundary.

## Control Flow

There is no runtime control flow inside this header slice. Control flow is introduced by consumers that expand these macros while programming hardware registers.

The visible consumer for this ASIC is `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c`, which includes both `gc_11_5_0_offset.h` and this mask header. Its flow uses this chunk as follows:

- `gfxhub_v11_5_0_get_invalidate_req()` builds a `GCVM_INVALIDATE_ENG0_REQ` value by setting `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, `INVALIDATE_L2_PTES`, `INVALIDATE_L2_PDE0/1/2`, `INVALIDATE_L1_PTES`, and `CLEAR_PROTECTION_FAULT_STATUS_ADDR`.
- `gfxhub_v11_5_0_print_l2_protection_fault_status()` decodes `GCVM_L2_PROTECTION_FAULT_STATUS` fields such as `CID`, `MORE_FAULTS`, `WALKER_ERROR`, `PERMISSION_FAULTS`, `MAPPING_ERROR`, and `RW`.
- GART enable initializes GCVM L2 cache state, enables `GCVM_CONTEXT0_CNTL`, disables identity aperture registers, configures contexts 1-15 through repeated offset writes, and programs all 18 invalidation-engine address ranges.
- VM hub initialization derives register spacing from offset macros outside this chunk but composes interrupt/fault masks from this chunk's `GCVM_CONTEXT1_CNTL__..._MASK` values.

These generated constants therefore affect runtime control indirectly: they decide which bits are set, cleared, or decoded when the graphics VM hub is initialized, invalidated, faulted, or disabled.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants are compile-time data used to manipulate GC hardware state in MMIO registers.
- Hardware state controlled through consumers includes VM context enablement, page-table depth and block size, retry/no-retry behavior, VM fault interrupt/default policy, GCVM L2 cache and invalidation policy, L1 TLB controls, aperture routing, page fault status capture, translation assist request/response data, and invalidation-engine request/ack/address-range state.
- `*_SHIFT` and `*_MASK` pairs must agree. Field helpers usually compute `(value << SHIFT) & MASK`; any mismatch can silently truncate values, shift them into adjacent fields, or make `REG_GET_FIELD` decode the wrong value.
- Repeated VM context and invalidation-engine layouts create implicit stride-based behavior in consumers. The mask layout must remain identical across context instances and engine instances when the offset header and driver code assume regular spacing.

## Dependencies

- Direct source consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c`.
- Matching offset dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`; this chunk defines bit fields, while the offset header defines register addresses such as `regGCVM_CONTEXT0_CNTL`, `regGCVM_INVALIDATE_ENG0_REQ`, and `regGCVM_L2_PROTECTION_FAULT_STATUS`.
- Register helper dependency: AMDGPU macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, `SOC15_REG_OFFSET`, and field-write helpers depend on the generated naming convention.
- VM hub integration: `struct amdgpu_vmhub` fields in the broader AMDGPU code store computed register offsets, context spacing, invalidation-engine spacing, fault masks, and VM hub callbacks that rely on these definitions.
- Hardware contract dependency: the authoritative GC 11.5.0 register database/generator is outside this chunk. The header should be treated as generated ABI-like data for this ASIC rather than handwritten logic.

## Risks And Invariants

- Numeric fidelity is the central invariant. A single wrong shift or mask can compile cleanly while programming the wrong hardware bits.
- Names are API. Token-pasting helpers require exact register and field names; renaming `GCVM_INVALIDATE_ENG0_REQ__INVALIDATE_L2_PTES_MASK` or changing field suffixes breaks consumers even if the numeric value is unchanged.
- Shift/mask consistency must be preserved for every field. Multi-bit masks such as `GCVM_L2_PROTECTION_FAULT_STATUS__CID_MASK`, `GCVM_CONTEXTn_CNTL__PAGE_TABLE_BLOCK_SIZE_MASK`, and `GCVM_INVALIDATE_ENGn_REQ__FLUSH_TYPE_MASK` are especially sensitive to off-by-one width errors.
- Repeated register blocks must remain layout-compatible. Driver loops assume context and invalidation-engine instances can be addressed by register spacing from the offset header while using one field layout from this mask header.
- VM fault behavior is high impact. Incorrect default/interrupt/crash/retry fields in `GCVM_L2_PROTECTION_FAULT_CNTL*` or `GCVM_CONTEXTn_CNTL` can change whether faults are retried, redirected, interrupted, or escalated.
- Invalidation request bits are high impact. Incorrect `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, L1/L2 invalidate, or address-range masks can leave stale translations live or invalidate too broadly.
- Some fields are status-only or hardware-owned, such as busy, ready, fault, parity, ack, and semaphore bits. Consumers must not assume every macro is safe for arbitrary writes.
- The chunk is not a standalone header slice. It begins after the start of `RMI_UTCL1_CNTL1` and ends before the end of the address-range engine series.

## Unresolved Cross-Chunk References

- Lines before 7373 contain the include guard, earlier GC/RMI register families, and the first part of `RMI_UTCL1_CNTL1`; this chunk only contains the tail of that register's field definitions.
- Lines after 9768 contain the remainder of `GCVM_INVALIDATE_ENG7_ADDR_RANGE_LO32`, the corresponding high word, later invalidation-engine address-range fields, and the rest of the generated header.
- Offset definitions for all visible registers are outside this chunk in `gc_11_5_0_offset.h`; absolute MMIO addresses and register spacing cannot be validated from this chunk alone.
- Runtime behavior beyond the visible `gfxhub_v11_5_0.c` usage may be mediated by common AMDGPU VM hub helpers, SOC15 register helpers, interrupt handling, and KFD/VM code outside this header.
- The generated source database that explains reserved bits, hardware access type, reset values, and field enumerations is not present in this chunk.
