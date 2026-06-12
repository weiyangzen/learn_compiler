# Chunk Research: chunk_d77c2b496af6_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`
Line range: 7200-9718

## Scope

This chunk is a generated AMD MMHUB 2.3.0 mask/shift header segment. It contains only preprocessor constants for MMHUB/MMVM register bitfields: `...__SHIFT` values and `..._MASK` values grouped by register-name comments and address-block comments. There are no functions, structs, enums, includes, executable statements, or local control branches in this range.

The chunk starts in the middle of `MMVM_L2_PROTECTION_FAULT_CNTL`, after that register's shift definitions and first two mask definitions, and ends in the middle of `MMVM_INVALIDATE_ENG6_REQ`, before the final masks for that register. The requested slice contains 2,103 `#define` lines: 1,046 shift definitions and 1,057 mask definitions.

## APIs And Definitions

The API surface is the set of macro names consumed by AMDGPU and display register helpers. These macros are paired with offset macros from `mmhub_2_3_0_offset.h`; callers pass a register name and field name to helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`, which expand to the corresponding `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.

Major visible register families include:

- L2 protection-fault controls and status: the tail of `MMVM_L2_PROTECTION_FAULT_CNTL`, `MMVM_L2_PROTECTION_FAULT_CNTL2`, MM-specific no-retry interrupt masks, `MMVM_L2_PROTECTION_FAULT_STATUS`, fault logical address registers, default physical address registers, and identity aperture/physical-offset fields.
- L2 control and cache policy registers: `MMVM_L2_CNTL4`, MM group real-time-class bits for groups 0-31, reserved-client bank-selection registers, cache parity control, IH log control/busy status, clock-gating controls, GCR controls, and PTE cache dump control/read fields.
- VM context control registers: `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL`, each defining enable, page-table depth/block size, retry permissions, fault interrupt/default behavior, destination IDs, and execution-protection/default-rights fields.
- Per-PF/VF fragment-size controls: global `MMVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and context-specific `MMVM_L2_CONTEXT0_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` through context 15.
- MM VM L2 and UTCL2 performance-counter configuration and result registers: `MMMC_VM_L2_PERFCOUNTER[0-7]_CFG`, `MMUTCL2_PERFCOUNTER[0-3]_CFG`, result controls, and low/high result words.
- Shared hypervisor-visible VM state: `MMMC_VM_FB_SIZE_OFFSET_VF0` through `VF31`, IOMMU MMIO/control fields, MARC base/relocation/length registers, and per-VF PCIe ATS controls.
- Shared PF/VC VM aperture and memory state: northbridge MMIO aperture fields, top-of-DRAM, frame-buffer offset and system aperture defaults, memory power and steering fields, cacheable/local-HBM ranges, active function ID, harvest bypass groups, frame-buffer/AGP/system aperture locations, and MX L1 TLB controls.
- ATC L2 performance-counter config/result fields.
- Page-table address registers for contexts 0-15: base, start, end, and reserve low/high fields.
- Invalidation-engine registers: complete field definitions for engines 0-5 and the beginning of engine 6, including semaphores, request fields, acknowledgements, address-range low/high fields, and reserve registers.

## Control Flow

There is no runtime control flow in this header chunk. Control impact is indirect through macro expansion in consumers:

1. MMHUB code includes `mmhub_2_3_0_offset.h` and this mask/shift header.
2. Register helper macros combine a symbolic register and field name into the visible `__SHIFT` and `_MASK` macros.
3. The helper masks, shifts, and merges bitfield values for MMIO writes or extracts fields from MMIO reads.
4. MMHUB setup code programs VM context state, fault handling, page-table ranges, L2 behavior, and invalidation requests using those expanded constants.

For example, `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c` uses `MMVM_INVALIDATE_ENG0_REQ` fields to build invalidation requests, `MMVM_L2_PROTECTION_FAULT_STATUS` fields to decode fault logs, and `MMVM_CONTEXT0/1_CNTL` fields to configure VM contexts. The same file derives register distances from offset macros while relying on this chunk for field layout.

## State And Data Effects

The chunk has no mutable state and performs no reads or writes itself. Its constants define the compile-time bit layout for hardware state held in MMHUB registers.

State represented by these fields includes:

- Protection-fault policy: which fault types use default handling, which clients interrupt on retry/no-retry/PRT faults, whether subsequent fault-address updates are allowed, and whether faults may crash on retry/no-retry paths.
- Protection-fault reporting: more-faults, walker-error, permission-fault, mapping-error, client ID, read/write direction, atomic flag, VMID, VF bit, and VFID extraction.
- VM context configuration: enable bits, page-table depth/block size, range/PDE/valid/read/write/execute handling, dummy-page behavior, request retry permission, destination IDs, and context-specific invalidation/fault behavior.
- Page-table and aperture state: logical and physical page addresses, context page-table base/start/end values, system aperture limits/defaults, frame-buffer and AGP ranges, MARC windows, and HBM/cacheable ranges.
- SR-IOV/PF/VF state: per-VF frame-buffer size/offset, PCIe ATS controls for VF0-VF31, active function ID, and shared virtualization reset request bits.
- Cache, TLB, and invalidation state: L2 cache controls, cache fragment sizes, PTE cache dump fields, invalidation-engine semaphores/requests/acks, per-VMID invalidation masks, flush type, L2 PTE/PDE/L1 PTE invalidation bits, optional fault-address clear, request logging, and 4K-only invalidation.
- Observability state: L2/UTCL2/ATC performance-counter selection, result controls, low/high result reads, IH log status, parity status, and clock-gating busy/control fields.

## Dependencies

- Primary consumer in this tree: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c`, which includes this header and the matching offset/default headers for MMHUB 2.3.0.
- Display-side consumer: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, which also includes `mmhub_2_3_0_offset.h` and this mask/shift header alongside DCN 3.1 register headers.
- Matching offset header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_offset.h`; this chunk supplies field positions, not MMIO register addresses.
- Matching defaults header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_default.h`; default reset values or generated defaults are outside this chunk.
- Register helper infrastructure: AMDGPU helpers/macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15`, `RREG32_SOC15`, `WREG32_SOC15_OFFSET`, and `SOC15_REG_OFFSET`.
- VMHUB state code depends on adjacent offset constants such as `mmMMVM_CONTEXT1_CNTL - mmMMVM_CONTEXT0_CNTL` and `mmMMVM_INVALIDATE_ENG1_REQ - mmMMVM_INVALIDATE_ENG0_REQ` matching the repeated field layouts defined here.

## Risks And Invariants

- Numeric fidelity is the core invariant. A one-bit mask or shift error can make callers program the wrong field while still compiling cleanly.
- Register and field names are part of a token-pasting API. Renaming a macro, changing the double-underscore convention, or changing suffix spelling breaks `REG_SET_FIELD`/`REG_GET_FIELD` users.
- The chunk boundaries are not self-contained. Line 7200 starts after `MMVM_L2_PROTECTION_FAULT_CNTL` shift definitions and two mask definitions; line 9718 ends before the remaining `MMVM_INVALIDATE_ENG6_REQ` masks.
- Context registers 0-15 repeat the same field pattern. Consumers assume this regularity when applying VMID/context distances from the offset header; generated drift in one context could silently corrupt only one VMID's behavior.
- Invalidation engines repeat the same field pattern. MMHUB code computes engine register spacing from engine 0/1 offsets, so mask/shift mismatches in later engines would not be caught by the distance calculation.
- Some fields are wide bitmaps, not scalar booleans, such as client interrupt masks, per-VMID invalidation masks, per-group real-time-class masks, and per-VF controls. Treating them as single-bit flags would lose information.
- Several `*_RESERVE*` registers expose full-width `DUMMY` masks. These should remain generated placeholders unless hardware documentation says otherwise.
- Field names with similar wording encode different behavior, for example fault interrupt enables versus default fault-enable behavior, retry versus no-retry interrupt masks, and page-migration retry controls. Mechanical substitution across these names is risky.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `MMVM_L2_PROTECTION_FAULT_CNTL`, including the register comment, all shift definitions, and the masks for `CLEAR_PROTECTION_FAULT_STATUS_ADDR` and `ALLOW_SUBSEQUENT_PROTECTION_FAULT_STATUS_ADDR_UPDATES`.
- Next chunk: the remaining `MMVM_INVALIDATE_ENG6_REQ` masks for `INVALIDATE_L1_PTES`, `CLEAR_PROTECTION_FAULT_STATUS_ADDR`, `LOG_REQUEST`, and `INVALIDATE_4K_PAGES_ONLY`, followed by engine 6 acknowledgement/address-range fields and later invalidation engines.
- The offset header is required to resolve actual MMIO addresses for every register named here.
- The default header and hardware-generated register database are required to verify reset values, reserved-bit policy, and whether every visible placeholder or alias is intentional.
- Runtime semantics such as ordering requirements for invalidation semaphores/acks, fault-clear timing, and performance-counter sampling are implemented in consumer code or hardware documentation, not in this macro-only chunk.
