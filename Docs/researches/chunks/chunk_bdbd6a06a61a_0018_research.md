# Chunk Research: chunk_bdbd6a06a61a_0018

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`  
Line range: 42389-44638

## Scope And Shape

This chunk is the final 2,250 lines of `gc_12_1_0_sh_mask.h`, a generated AMD GPU GC 12.1.0 register field mask header. It contains only C preprocessor constants: approximately 1,851 `#define` entries, split almost evenly between `__SHIFT` and `_MASK` field definitions, followed by the file-closing `#endif` on line 44638.

The exposed "API" is macro-level rather than function-level. Consumers include this header to construct, mask, decode, or compare hardware register bitfields for GCVM, UTCL2/L2TLB/ATC L2, performance counters, and shader queue wave debug state. There are no functions, structs, enums, inline helpers, includes, or direct side effects in this chunk.

## Macro API Surface

The chunk begins in the middle of `GCVM_INVALIDATE_ENG12_REQ` and then defines complete repeated families for:

- `GCVM_INVALIDATE_ENG13_REQ` through `GCVM_INVALIDATE_ENG17_REQ`: invalidation request fields such as per-VMID request bits, flush type, L2 PTE/PDE invalidation controls, L1 PTE invalidation, protection-fault clearing, logging, 4K-only invalidation, and PDE3 invalidation.
- `GCVM_INVALIDATE_ENG0_ACK` through `GCVM_INVALIDATE_ENG17_ACK`: acknowledgement and semaphore fields for invalidation engines.
- `GCVM_INVALIDATE_ENG0_ADDR_RANGE_*` through `GCVM_INVALIDATE_ENG17_ADDR_RANGE_*`: low/high address range fields associated with invalidation engines.
- `GCVM_CONTEXT0_PAGE_TABLE_*` through `GCVM_CONTEXT15_PAGE_TABLE_*`: low/high base, start, and end address field macros for per-context page tables.
- `GCVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and `GCVM_L2_CONTEXT0...15_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES`: shared and per-context L2 PTE cache fragment sizing and bank-select fields.
- Multiple address blocks for `CHIP_XCD_gfxip_aigc_gcutcl2_inst0_*`, covering VF, PR, PL, HV, PSP, ATC L2, and L2TLB decode spaces.
- `GCMC_VM_L2_PERFCOUNTER*`, `GCUTCL2_PERFCOUNTER*`, `GC_ATC_L2_PERFCOUNTER*`, and `GC_L2TLB_PERFCOUNTER*`: performance counter result/config/control fields.
- `GCVM_PCIE_ATS_CNTL`, `GCMC_VM_NB_*`, XGMI/GPUIOV, cacheable/local/LPDDR/FB aperture fields, IOMMU and translation-bypass fields, and virtual reset controls.
- `GC_ATC_L2_*`: ATC L2 control, cache data, status, clock gating, port control, bank masks, fault control/status/address fields.
- `GC_L2TLB_*`: TMZ, credit safety, MTYPE encoding, compression enable, retry-timeout status, reserved-space encoding status, and ECC/parity injection controls.
- `SQ_*`: shader queue local debug status/control, wave mode/status/state, register/LDS allocation, instruction-buffer status, performance snapshot data, exception/trap flags, scratch/PC/TTMP/M0/EXEC registers, hardware IDs, scheduling mode, DVGPR allocation, and XNACK state/mask fields.

Each register field typically has a pair:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted 32-bit mask, usually with an `L` suffix.

This convention is the main contract. Downstream code is expected to combine these with register read/write helpers from other AMDGPU headers rather than call anything from this file.

## Control Flow

There is no executable control flow. The only ordering is declaration order, which mirrors hardware register blocks and repeated register instances. Important structural transitions visible in this chunk are:

- The chunk starts after the first part of `GCVM_INVALIDATE_ENG12_REQ`, so the `PER_VMID_INVALIDATE_REQ` and `FLUSH_TYPE` shift fields for engine 12 are outside this line range while the rest of engine 12's shifts and masks are inside it.
- Invalidation request macros are followed by invalidation acknowledgement macros, address range macros, context page-table address macros, cache fragment size macros, then several hardware address blocks.
- The final major transition is from GCVM/UTCL2/L2TLB/ATC L2 register fields into `gfx_se_sqind` shader queue indexed register fields.
- The file ends in this chunk with `#endif`, so the header guard or conditional opening is outside this chunk.

## State Modeled

The state represented is hardware register state, not C storage state.

The GCVM invalidation families model TLB/cache invalidation requests and acknowledgements per engine and per VMID. Request fields can target L2 PTEs, multiple L2 PDE levels, L1 PTEs, fault status clearing, request logging, and 4K-only invalidation. Acknowledgement fields expose per-VMID acknowledgement bits and a semaphore bit.

The GCVM context page-table families model low/high halves of page-table base, start, and end addresses for contexts 0 through 15. These macros are likely paired with register offset definitions in neighboring `*_offset.h` or `*_d.h` files.

The L2/ATC/L2TLB sections model memory translation, caching, apertures, and fault handling state:

- PTE cache fragment sizing and bank selection.
- PCIe atomic and ATS/ATC enablement.
- L2/ATC/L2TLB performance counter selection, mode, enable, clear, trigger, and result fields.
- NB MMIO base/limit, PCI control/arbitration, top-of-DRAM, XGMI LFB, GPUIOV enable, FB and system-memory aperture boundaries.
- IOMMU enablement, GPU-host translation, translation assist, bypass-by-VMID, default page-on-fault fields, and compression override controls.
- ATC L2 cache data visibility, fault status, fault address capture, cache invalidation mode, clock gating, SDP port controls, and bank selection.
- L2TLB retry-timeout and reserved-space-encoding diagnostic state, including VMID, VF/VFID, permission bits, TMZ, client ID, TLB ID, clear bits, and PCIe atomic indicators.

The `SQ_*` section models shader wave/debug state:

- Busy and wave slot status.
- Wave execution mode, wave status, privileged state, GPR/LDS/DVGPR allocation, instruction-buffer counters, XNACK state, hardware identity, scheduling, scratch base, PC, TTMP registers, M0, and EXEC masks.
- Exception and trap fields split between privileged exception flags, user exception flags, and trap controls.
- Performance snapshot fields for issue state, no-issue reasons, wave IDs, counters, arbitration issued/stalled flags, and sampled PC.

## Dependencies And Integration

This header depends on AMDGPU's generated register definition ecosystem for meaning and use:

- Register address/offset macros are expected to live in companion generated headers, not in this chunk.
- Register read/write/update helpers are external to this header. These masks are raw constants used by those helpers.
- The numeric field layout depends on the GC 12.1.0 hardware register specification and generated ASIC register database.
- Naming conventions must remain aligned with other AMDGPU headers. Code commonly constructs values by shifting a field value by `__SHIFT` and masking with `_MASK`.

There are no direct include dependencies visible in the chunk body, but the closing `#endif` confirms this is part of a guarded header whose opening guard appears earlier in the file.

## Risks And Edge Cases

- The chunk begins mid-register family. Any standalone analysis of `GCVM_INVALIDATE_ENG12_REQ` from this chunk alone is incomplete because its early fields are in the previous chunk.
- The macros are generated and highly repetitive. Manual edits risk subtle field drift across repeated engine/context/perf-counter instances.
- Many masks occupy high bits, including bit 31 fields such as enable/clear/status indicators. Consumers should use unsigned or appropriately wide arithmetic when composing values to avoid signedness surprises from `L`-suffixed constants.
- Several register families encode control and clear bits next to status fields, such as fault clearing, retry-timeout clearing, performance counter clearing, and virtual reset controls. Incorrect use can acknowledge or clear hardware state rather than only observe it.
- Address fields are split across low/high registers and often use partial masks such as 25-bit, 28-bit, or 20-bit ranges. Consumers must combine these with the companion register offsets and hardware address granularity rules from outside this chunk.
- Debug and wave-state fields expose privileged execution, trap, fault, XNACK, and shader scheduling state. Mis-decoding these fields can affect diagnostics, hang analysis, and fault reporting.

## Unresolved Cross-Chunk References

- `GCVM_INVALIDATE_ENG12_REQ` starts before line 42389. The full field set and section comment for engine 12 must be read from the preceding chunk.
- `GCVM_INVALIDATE_ENG0_REQ` through `GCVM_INVALIDATE_ENG11_REQ` are outside this chunk and are needed to confirm whether all invalidate request engines use the same bit layout.
- The header guard, SPDX/license material, generated-file provenance, include context, and any earlier address block markers are outside this chunk.
- Register offset definitions and enum/value definitions for field contents are not present here; they must be resolved from companion AMD GC 12.1.0 register headers and driver call sites.
- Because this chunk ends the file, no later chunk can add more macros, but the final per-file report must merge this tail with earlier chunks to describe the full header consistently.
