# Chunk Research: chunk_e0e5ba442fde_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`
Line range: 4763-7208

## Scope And Role

This chunk is a generated AMDGPU ASIC register bitfield header segment for MMHUB 3.0.0. It exposes C preprocessor constants, not executable functions: every visible API is a `#define` naming a register field shift or mask. Driver code elsewhere includes this header and combines these constants with register address headers and AMDGPU register helper macros to compose or decode MMHUB/MMVM/MMUTCL2 register values.

The range begins in the middle of the `MMVM_L2_CNTL3` register definition and ends in the middle of `MMUTCL2_HARVEST_BYPASS_GROUPS`, so both edge registers depend on adjacent chunks for complete field coverage.

## API Surface

The exported API in this chunk is the macro namespace for register fields:

- `MMVM_*__*__SHIFT` and `MMVM_*__*_MASK` macros for MMVM L2 control, status, protection-fault, context, invalidate-engine, address-range, page-table, and per-PF/VF fragment-size registers.
- `MMMC_VM_*__*__SHIFT` and `MMMC_VM_*__*_MASK` macros for MMVM/MMC-facing performance counters, VF framebuffer size/offset windows, default system aperture, steering, cacheable/local address apertures, APT control, local framebuffer locking, and no-allocate policy.
- `MMUTCL2_*__*__SHIFT` and `MMUTCL2_*__*_MASK` macros for UTCL2 credit safety, performance counters, clock-gating controls, busy controls, and the partial harvest-bypass-groups register.
- `MMVML2_*__*__SHIFT` and `MMVML2_*__*_MASK` macros for walker and interrupt credit-safety controls.

The constants follow the common generated register-header contract: `SHIFT` gives the least-significant bit position and `MASK` gives the already-shifted bit mask. Callers must shift values before applying masks, usually through existing AMDGPU field macros rather than open-coded arithmetic.

## Register Families Covered

Initial MMVM L2 fields include:

- L2 cache/status reporting: `MMVM_L2_STATUS` reports L2 busy state, context-domain busy bits, and PTE/PDE parity-error findings.
- Dummy page fault handling: `MMVM_DUMMY_PAGE_FAULT_CNTL`, `MMVM_DUMMY_PAGE_FAULT_ADDR_LO32`, and `MMVM_DUMMY_PAGE_FAULT_ADDR_HI32` control and identify dummy-page fault matching.
- Invalidate control: `MMVM_INVALIDATE_CNTL` exposes PRI alternation and max outstanding invalidate-register controls.
- Protection fault configuration/status: `MMVM_L2_PROTECTION_FAULT_CNTL`, `CNTL2`, `MM_CNTL3`, `MM_CNTL4`, `STATUS`, fault address, and default physical address registers define interrupt/default behavior, no-retry/retry fault policies, CID/VMID/VF status extraction, and fault-address fields.
- Identity aperture and physical offset fields for L2 context identity mappings.
- L2 control extensions: `MMVM_L2_CNTL4`, group real-time class assignment, bank-select reserved CIDs, cache parity control, clock-gating controls, `MMVM_L2_CNTL5`, global control, busy control, PTE cache dump controls, bank-select masks, and credit-safety knobs.

The `mmhub_mmutcl2_mmvml2vcdec` address block then dominates the chunk:

- `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL` define repeated per-VM-context controls: context enable, page-table depth and block size, retry behavior, and per-fault interrupt/default-enable bits for range, dummy page, PDE0, valid, read, write, and execute faults.
- `MMVM_CONTEXTS_DISABLE` provides one disable bit per context 0-15.
- `MMVM_INVALIDATE_ENG0_SEM` through `ENG17_SEM` expose per-engine semaphore fields.
- `MMVM_INVALIDATE_ENG0_REQ` through `ENG17_REQ` define per-engine invalidation request bits: per-VMID invalidation, flush type, L2 PTE/PDE invalidation controls, L1 PTE invalidation, protection-fault status clearing, logging, and 4K-only invalidation.
- `MMVM_INVALIDATE_ENG0_ACK` through `ENG17_ACK` expose per-VMID acknowledge bits and semaphore acknowledge.
- `MMVM_INVALIDATE_ENG0_ADDR_RANGE_*` through `ENG17_ADDR_RANGE_*` define low/high logical page address ranges used with targeted invalidations.
- `MMVM_CONTEXT0_PAGE_TABLE_BASE_ADDR_*` through `CONTEXT15_PAGE_TABLE_BASE_ADDR_*`, plus corresponding `START_ADDR_*` and `END_ADDR_*`, expose per-context page-directory base and valid virtual page range fields.
- `MMVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and `MMVM_L2_CONTEXT0_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` through `CONTEXT15_*` define PF/VF PTE fragment-size fields for PTE cache behavior.

Later address blocks are shorter:

- `mmhub_mmutcl2_mmvml2pldec`: `MMMC_VM_L2_PERFCOUNTER0_CFG` through `7_CFG` and `MMUTCL2_PERFCOUNTER0_CFG` through `3_CFG` define perf selection, selection end, mode, enable, and clear fields; result-control registers select counters and define start/stop triggers, enable-any, clear-all, and stop-on-saturate.
- `mmhub_mmutcl2_mmvml2prdec`: performance counter low/high result fields, including low counter bits, high counter bits, and compare value fields for `MMMC_VM_L2_PERFCOUNTER_*` and `MMUTCL2_PERFCOUNTER_*`.
- `mmhub_mmutcl2_mmvmsharedhvdec`: `MMMC_VM_FB_SIZE_OFFSET_VF0` through `VF15` define per-virtual-function framebuffer size and offset fields.
- `mmhub_mmutcl2_mmvmsharedpfdec`: shared PF decode controls for framebuffer offset, system aperture default address, steering, memory power light-sleep timing, cacheable DRAM and local sysmem apertures, APT behavior, local framebuffer aperture and lock, UTCL2 clock/busy controls, framebuffer no-allocate policy, and the start of harvest bypass groups.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is compile-time name binding:

1. A C source includes this header, usually together with matching offset/register-address headers.
2. The preprocessor expands the selected field `SHIFT` and `MASK` constants.
3. Driver helper macros use those constants to set, clear, extract, or compare hardware register fields.
4. Hardware behavior changes when the resulting register values are written by code outside this header.

The repeated context and invalidate-engine blocks make implicit control patterns visible: driver code is expected to program the same field layout across contexts 0-15 and invalidate engines 0-17, often by selecting indexed register addresses from companion headers and applying these shared field semantics.

## State Model

This header stores no software state. It describes hardware state layout:

- Fault state: protection fault status, logical fault address, default physical fallback address, retry/no-retry interrupt enablement, client/VF/VMID fields, and "more faults" status.
- Translation/cache state: L2 cache control, parity control, PTE/PDE cache dump controls, bank selection, PTE cache fragment sizes, and context page-table base/start/end apertures.
- Invalidation state: per-engine semaphores, request bits, acknowledge bits, and optional address ranges.
- Virtualization state: per-context enable/default fault policies and per-VF framebuffer size/offset mappings.
- Power/performance state: clock-gating delay/hysteresis fields, busy override/always-busy fields, memory light-sleep setup/hold, and performance counter configuration/result fields.
- Aperture/address state: system aperture default address, cacheable/local memory ranges, local framebuffer ranges and lock control.

Because the constants are literal masks and shifts, stale or mismatched values would directly corrupt hardware register programming without compiler-level type checking.

## Dependencies

Visible dependencies are structural rather than include-based:

- Companion register address headers are required to turn these field masks into actual MMIO register accesses.
- AMDGPU register access helpers are expected to consume the `__SHIFT` and `__MASK` naming convention.
- Hardware documentation or generated register databases are the real source of truth for bit positions and meanings.
- The file-wide include guard, license, generator provenance, and earlier/later register families live outside this chunk.

The visible `addressBlock` comments identify hardware decode groups and should align with matching address definitions in nearby `mmhub_3_0_0_*` headers.

## Risks

- Edge incompleteness: line 4763 starts after the `MMVM_L2_CNTL3` comment and earlier field shifts; line 7208 contains only the `MMUTCL2_HARVEST_BYPASS_GROUPS__BYPASS_GROUPS__SHIFT` macro while its mask appears in the next line outside this chunk.
- Repetition risk: context, invalidate-engine, and VF blocks are highly repetitive. A single generated off-by-one bit position or copy/paste mismatch would affect multiple VM contexts, invalidate engines, or virtual functions.
- Width risk: many fields use full-width masks such as `0xFFFFFFFFL` and split low/high address fields. Callers must use appropriate integer widths and combine high/low pieces correctly.
- Hardware coupling risk: macros such as fault policy defaults, retry behavior, cache invalidation type, and aperture controls encode hardware behavior with no semantic validation in C.
- Naming-contract risk: downstream code likely derives field names by convention; renaming or changing the `REGISTER__FIELD_{SHIFT,MASK}` pattern would break compile-time consumers.
- Partial-range research risk: field meaning is inferred from names only; detailed behavioral semantics require cross-checking generated register documentation and the code that writes these fields.

## Unresolved Cross-Chunk References

- `MMVM_L2_CNTL3` is partially defined before line 4763. The full register block, including its comment and earlier shift definitions, belongs to the previous chunk.
- `MMUTCL2_HARVEST_BYPASS_GROUPS` continues after line 7208 with at least its mask macro; the following `MMUTCL2_GROUP_RET_FAULT_STATUS` block is outside this chunk.
- File-level consumers that include this header and actual MMIO programming sites are outside this chunk, so no concrete call sites are visible here.
- The header guard and any top-level generated-file metadata are outside this line range.
