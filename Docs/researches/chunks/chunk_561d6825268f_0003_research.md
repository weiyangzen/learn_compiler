# Chunk Research: chunk_561d6825268f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`
Line range: 4759-7201

## Scope

This chunk is a generated AMDGPU MMHUB 3.0.2 register shift/mask header segment. It contains no functions, data objects, branches, loops, or runtime control flow. Its API is the set of preprocessor constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers use these constants to compose, extract, and update bitfields in MMHUB/MMVM/MMUTCL2 hardware registers. The chunk starts inside the `MMVM_L2_CNTL4` field list and ends inside the `MMMC_VM_MX_L1_TLB_CNTL` field list, so both boundary registers require adjacent chunks for complete field coverage.

## API Surface

The visible constants cover several MMHUB register families:

- L2 control and cache behavior: trailing `MMVM_L2_CNTL4` fields; `MMVM_L2_MM_GROUP_RT_CLASSES`; reserved-client bank selection registers; cache parity controls; L2 CGTT clock and busy controls; `MMVM_L2_CNTL5`; GCR enable/client ID; PTE cache dump controls; L2 bank select masks.
- GPUVA VMID translation-assist registers: request and response low/high address words plus control/result bits such as `CLIENT_ID`, `VMID`, `PERMISSION_FAULT`, `MAPPING_ERROR`, `TRANSACTION_ID`, `ATS_TRANSLATION`, and physical-system-page fields.
- Credit safety registers: `MMUTCL2_CREDIT_SAFETY_GROUP_RET_CDC`, `MMUTCL2_CREDIT_SAFETY_GROUP_CLIENTS_INVREQ_CDC`, `MMUTCL2_CREDIT_SAFETY_GROUP_CLIENTS_INVREQ_NOCDC`, `MMVML2_CREDIT_SAFETY_IH_FAULT_INTERRUPT`, and `MMVML2_WALKER_CREDIT_SAFETY_FETCH_RDREQ`.
- `addressBlock: mmhub_mmutcl2_mmvml2vcdec`: virtual-context decode registers for 16 MMVM contexts, 18 invalidate engines, context page table bounds, and per-PF/VF PTE cache fragment size controls.
- `addressBlock: mmhub_mmutcl2_mmvml2pldec`: performance-counter configuration registers for `MMMC_VM_L2_PERFCOUNTER0_CFG` through `7_CFG`, `MMUTCL2_PERFCOUNTER0_CFG` through `3_CFG`, and shared result-control registers.
- `addressBlock: mmhub_mmutcl2_mmvml2prdec`: performance-counter low/high result words for `MMMC_VM_L2_PERFCOUNTER` and `MMUTCL2_PERFCOUNTER`.
- `addressBlock: mmhub_mmutcl2_mmvmsharedhvdec`: per-VF framebuffer size/offset registers `MMMC_VM_FB_SIZE_OFFSET_VF0` through `VF15`.
- `addressBlock: mmhub_mmutcl2_mmvmsharedpfdec`: shared PF aperture, framebuffer, local sysmem, steering, memory power, CGTT, no-allocate, harvest-bypass, and group fault-status registers.
- `addressBlock: mmhub_mmutcl2_mmvmsharedvcdec`: shared VC framebuffer/AGP/system-aperture registers and the beginning of `MMMC_VM_MX_L1_TLB_CNTL`.

## Register Families And Fields

The L2/cache portion defines masks and shifts for:

- Group real-time class membership, with one bit per group from `GROUP_0_RT_CLASS` through `GROUP_31_RT_CLASS`.
- Reserved read/write client IDs and cache invalidation/private/fragment controls in `MMVM_L2_BANK_SELECT_RESERVED_CID` and `MMVM_L2_BANK_SELECT_RESERVED_CID2`.
- Parity checking and forced parity mismatch controls for 4K PTE, bigK PTE, and PDE caches, including forced bank/cache/association selectors.
- Clock-gating and busy behavior through `MMVM_L2_CGTT_CLK_CTRL`, `MMVM_L2_CGTT_BUSY_CTRL`, `MMUTCL2_CGTT_CLK_CTRL`, and `MMUTCL2_CGTT_BUSY_CTRL`.
- Walker and L2 cache behavior in `MMVM_L2_CNTL5`, including smallK fragment size, walker priority client ID, PDE no-allocate/MTYPE controls, and fine-grain clock-gating disable bits.
- PTE cache dump indexing and readback, with `ENABLE`, `READY`, `BANK`, `CACHE`, `ASSOC`, `INDEX`, and `DATA` fields.

The MMVM context-control block repeats the same field layout for `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL`. Each context has constants for enabling the context, page-table depth and block size, retry behavior, and default/interrupt handling for range, dummy page, PDE0, valid, read, write, execute, and secure protection faults.

The invalidation block repeats across `MMVM_INVALIDATE_ENG0` through `MMVM_INVALIDATE_ENG17`:

- `*_SEM` exposes a single `SEMAPHORE` bit.
- `*_REQ` exposes per-VMID invalidation request bits, flush type, L2 PTE/PDE0/PDE1/PDE2 invalidation selectors, L1 PTE invalidation, clear-protection-fault-status, log-request, and 4K-page-only controls.
- `*_ACK` exposes per-VMID acknowledge bits.
- `*_ADDR_RANGE_LO32` and `*_ADDR_RANGE_HI32` define 32-bit low and 16-bit high portions for invalidate address range programming.

The context page-table address block repeats for contexts 0-15:

- `MMVM_CONTEXTn_PAGE_TABLE_BASE_ADDR_LO32` and `_HI32` provide physical page number low 32 bits and high 16 bits.
- `MMVM_CONTEXTn_PAGE_TABLE_START_ADDR_LO32` and `_HI32` provide logical page number low 32 bits and high 4 bits.
- `MMVM_CONTEXTn_PAGE_TABLE_END_ADDR_LO32` and `_HI32` provide logical page number low 32 bits and high 4 bits.

The per-PF/VF PTE fragment-size block defines a global `MMVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` register and per-context variants for contexts 0-15. Each has `L2_CACHE_SMALLK_FRAGMENT_SIZE`, `L2_CACHE_BIGK_FRAGMENT_SIZE`, and `BANK_SELECT` fields.

The performance-counter control blocks define selection ranges and modes:

- `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR` for each counter config register.
- Result-control fields `PERF_COUNTER_SELECT`, `START_TRIGGER`, `STOP_TRIGGER`, `ENABLE_ANY`, `CLEAR_ALL`, and `STOP_ALL_ON_SATURATE`.
- Result readback fields split into `COUNTER_LO`, `COUNTER_HI`, and `COMPARE_VALUE`.

The shared-memory/aperture block defines:

- VF framebuffer size/offset pairs for VF0-VF15.
- PF framebuffer offset, default system-aperture physical address low/high parts, steering, local/cacheable DRAM address ranges, local sysmem address ranges, local FB address ranges, and local FB lock.
- `MMMC_VM_APT_CNTL` fields for forced uncached MTYPE, direct system access, fragment aperture interaction mode, local checks, 2M fragment capping, and local sysmem aperture control.
- `MMMC_VM_FB_NOALLOC_CNTL` fields for local/remote FB no-PTE allocation and router no-allocation modes.
- Harvest bypass and group return fault status bitmaps.
- VC framebuffer location, AGP bounds/base, and system aperture low/high logical address bounds.

## Control Flow

There is no executable control flow in this chunk. Control-flow impact is indirect: driver code includes this header and chooses register values by OR-ing shifted field values with these masks, or by applying masks to read-modify-write hardware registers. The repeated register-family layout implies external loops or helper macros may iterate over contexts, invalidate engines, VFs, or performance counters using corresponding address constants from other generated headers.

## State Model

The chunk models hardware register state as 32-bit bitfields. State is not stored in this header; the constants describe how callers address these hardware fields. Notable state domains visible here are:

- MMVM L2 cache, parity, bank-selection, fragment-size, and clock-gating state.
- Translation-assist request/response state.
- VM context enablement, page-table geometry, retry policy, and protection-fault interrupt/default behavior.
- TLB/page-table invalidation request, acknowledgment, semaphore, and address-range state across 18 invalidate engines.
- Performance-counter configuration and readback state.
- SR-IOV-style VF framebuffer size/offset state for VF0-VF15.
- PF/shared aperture, framebuffer, AGP, sysmem, no-allocate, steering, and fault bitmap state.

## Dependencies

This header depends on C preprocessor inclusion only. The constants are expected to be paired with address/register-offset definitions from sibling generated MMHUB 3.0.2 headers, especially files with matching register names in the same `asic_reg/mmhub` include directory. Runtime users are likely AMDGPU MMHUB, VM, GART, SR-IOV, fault, invalidation, clock-gating, and performance-monitoring code that uses common AMD register helper macros to set fields from `*_SHIFT`/`*_MASK`.

The constants also depend on the hardware specification remaining synchronized with the generated values. Field names, bit positions, and masks are the ABI between kernel code and MMHUB 3.0.2 silicon.

## Risks

- A wrong mask or shift can silently program the wrong hardware bit, causing VM faults, stale TLB entries, broken invalidation acknowledgment, incorrect page-table bounds, unusable performance counters, or invalid framebuffer/aperture layout.
- The chunk contains many copy-patterned register families. Manual edits are risky because context numbers, invalidate engine numbers, and VF numbers are easy to desynchronize while still compiling.
- Boundary incompleteness matters for reviewers: `MMVM_L2_CNTL4` begins before this chunk, and `MMMC_VM_MX_L1_TLB_CNTL` continues after this chunk. Any analysis of those two registers needs adjacent chunks.
- The `L` suffix makes these constants C long literals. On normal kernel targets this is expected, but consumers should still use the established AMD register helper macros/types to avoid sign-extension or width mistakes around high-bit masks such as `0x80000000L`.
- Because this is generated hardware-definition code, semantic validation cannot be done by unit tests alone. Correctness depends on comparison against the source hardware register database and on integration tests that exercise MMHUB VM programming paths.

## Unresolved Cross-Chunk References

- Earlier chunk: complete field list and comment header for `MMVM_L2_CNTL4`, including fields before `BPM_CGCGLS_OVERRIDE`.
- Earlier chunk: surrounding include guards, license/header provenance, and any generator metadata for the full `mmhub_3_0_2_sh_mask.h` file.
- Earlier or sibling files: register offset/address definitions for every register named here; this chunk only supplies field masks and shifts.
- Later chunk: remaining `MMMC_VM_MX_L1_TLB_CNTL` masks after `ENABLE_ADVANCED_DRIVER_MODEL_MASK`, likely including masks for `ECO_BITS`, `MTYPE`, and any further fields.
- Later chunks: continuation of `mmhub_mmutcl2_mmvmsharedvcdec` and any subsequent address blocks needed to understand the full shared VC register map.
