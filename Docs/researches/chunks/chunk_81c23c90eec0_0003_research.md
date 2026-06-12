# Chunk Research: chunk_81c23c90eec0_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_1_sh_mask.h`  
Line range: 4847-7300

## Scope

This chunk is a generated AMDGPU MMHUB 3.0.1 register shift/mask header slice. It contains C preprocessor `#define` constants for register bit-field shifts and masks, starting in the tail of `MMVM_L2_PROTECTION_FAULT_CNTL2` and continuing through MMVM L2 protection-fault state, context controls, invalidation engines, page-table address fields, performance counters, shared VM apertures, and ATC L2 performance counter controls.

There are no functions, structs, enums, includes, runtime branches, or executable statements in this range. The exported surface is compile-time macro names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, each expanding to a hexadecimal integer literal.

## APIs And Exports

- L2 protection-fault macros cover `MMVM_L2_PROTECTION_FAULT_CNTL2` tail fields, MM read/write no-retry interrupt client masks, fault status decode bits, logged fault address registers, default physical fault address registers, context1 identity aperture low/high bounds, identity physical offsets, L2 control/cache/bank/parity/clock-gating/debug fields, and L2 credit-safety groups.
- `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL` expose identical per-context virtual-memory control fields: context enable, page-table depth/block size, retry behavior, and interrupt/default routing for range, dummy-page, PDE0, valid, read, write, execute, and secure protection faults.
- `MMVM_CONTEXTS_DISABLE` exports one bit per context, `DISABLE_CONTEXT_0` through `DISABLE_CONTEXT_15`.
- `MMVM_INVALIDATE_ENG0_SEM` through `MMVM_INVALIDATE_ENG17_SEM` define semaphore fields for 18 invalidate engines.
- `MMVM_INVALIDATE_ENG0_REQ` through `MMVM_INVALIDATE_ENG17_REQ` define per-engine TLB/cache invalidation request fields: per-VMID invalidate bitmap, flush type, invalidation of L2 PTE/PDE0/PDE1/PDE2 and L1 PTEs, protection-fault status-address clearing, request logging, and 4K-only invalidation.
- `MMVM_INVALIDATE_ENG0_ACK` through `MMVM_INVALIDATE_ENG17_ACK` define per-VMID ACK and `PAGE_TABLE_LEVEL` status fields.
- `MMVM_INVALIDATE_ENG0_ADDR_RANGE_LO32/HI32` through engine 17 expose invalidation range fields: 32 low bits of address plus high bits, `ENABLE`, and `FLUSH_ALL_VA_RANGES`.
- `MMVM_CONTEXT0_PAGE_TABLE_BASE_ADDR_*`, `START_ADDR_*`, and `END_ADDR_*` through context 15 define low/high portions of context page-table base, start, and end logical page numbers.
- `MMVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` plus context0-context15 variants define small-page fragment size, big-page fragment size, and bank select fields.
- `MMMC_VM_L2_PERFCOUNTER0_CFG` through `7_CFG`, `MMUTCL2_PERFCOUNTER0_CFG` through `3_CFG`, and their result-control/result-register macros provide performance counter select ranges, modes, enable/clear controls, start/stop triggers, saturate behavior, low counter bits, high counter bits, and compare values.
- Shared VM/MMIO aperture macros cover PCIe ATS (`MMVM_PCIE_ATS_CNTL`), northbridge MMIO base/limit/control/arbitration, top-of-DRAM registers, framebuffer offset/location, system aperture default/low/high addresses, steering, PF/VF reset and active-function identity, cacheable DRAM/local sysmem/local framebuffer windows, APT control, memory power light-sleep timing, CGTT clock/busy controls, harvest bypass groups, and retained-fault groups.
- ATC L2 performance counter macros define `MM_ATC_L2_PERFCOUNTER_LO/HI`, `MM_ATC_L2_PERFCOUNTER0_CFG`, `MM_ATC_L2_PERFCOUNTER1_CFG`, and `MM_ATC_L2_PERFCOUNTER_RSLT_CNTL`.

## Control Flow

This chunk has no runtime control flow. Compilation only sees a linear sequence of macro definitions and comments. The visible organization is generated-header grouping:

1. Continue the L2 protection-fault/control block that began before this chunk.
2. Enter `// addressBlock: mmhub_mmutcl2_mmvml2vcdec` for per-context VM controls, invalidate engines, page-table address registers, and per-PF/VF fragment-size fields.
3. Enter `mmhub_mmutcl2_mmvml2pldec` and `mmhub_mmutcl2_mmvml2prdec` for MM VM L2 and MMUTCL2 performance counter configuration/results.
4. Enter shared HV/PF/VC decode blocks for ATS, PCI/MMIO/aperture, framebuffer, AGP, system aperture, and L1 TLB fields.
5. Enter ATC L2 performance counter result and control decode blocks.
6. End just before the next `mmhub_mmutcl2_mmvml2pspdec` block, which starts after this requested range.

Ordering is still important for generated-file review: registers are grouped by address block and by repeated hardware instance number. Driver code normally consumes the macros by name, but regeneration diffs and cross-header consistency checks depend on stable grouping.

## State And Data Model

The state modeled here is MMHUB virtual-memory hardware register layout, not mutable C state. Each field is represented by a pair of macros: a bit position (`__SHIFT`) and a bit mask (`_MASK`). Consumers combine these macros with register read/modify/write helpers elsewhere in AMDGPU.

Major state families visible in this chunk:

- Fault reporting state: `MMVM_L2_PROTECTION_FAULT_STATUS` encodes multiple fault indicators plus client ID, read/write direction, atomic operation flag, VMID, VF/VFID, and PRT state. Adjacent address/default-address registers split logical and physical page addresses into low 32-bit and high 4-bit fields.
- VM context state: all 16 contexts share the same field layout for page-table enable/depth/block size and protection-fault interrupt/default policy.
- Invalidation state: 18 invalidate engines share semaphore, request, acknowledgment, and address-range layouts. Request fields can target VMIDs and specific cache/page-table levels; ACK fields report per-VMID completion plus page-table level.
- Address aperture state: page-table base/start/end and aperture/window registers split logical or physical page numbers across low and high registers. Many masks are full-width low 32-bit values plus narrow high nibble or high-address fields.
- Cache and bank state: L2 control, bank-select, cache parity, PTE cache dump, and per-PF/VF fragment-size macros describe cache partitioning, bank selection, parity injection/checking, and fragment sizing.
- Virtualization state: PF/VF reset, active function ID, VFID, per-PF/VF fragment sizes, harvest bypass groups, and group retained-fault status are exposed as bitfields.
- Performance counter state: MM VM L2, MMUTCL2, and ATC L2 counters use a common pattern of configurable event select ranges, counter modes, enable/clear bits, result counter selection, start/stop triggers, saturation control, and low/high result registers.

## Dependencies

This chunk depends on the outer header context for the include guard, license, generated naming convention, and earlier/later register groups. It has no local `#include` directives.

Practical consumers depend on matching AMDGPU register offset/name headers in the same generated ASIC register tree. This file provides field positions and masks only; it does not provide register addresses or reset defaults. Typical users are MMHUB/GMC/VM setup, fault handling, TLB invalidation, aperture programming, SR-IOV virtualization, clock-gating, and performance-counter code that include this header and use exact macro names with register access helpers.

The macro values also depend on the hardware register specification for MMHUB 3.0.1. The file appears generated, so the authoritative source for field meanings, reserved bits, access type, and reset values is outside this chunk.

## Risks And Fragility

- The range starts mid-register: only the final two `MMVM_L2_PROTECTION_FAULT_CNTL2` mask definitions are visible here. A merged report needs the previous chunk to describe that register completely.
- The repeated context, invalidate-engine, page-table-address, and fragment-size groups are highly regular. Manual edits can create one-off drift that compiles cleanly but targets the wrong hardware bit.
- The chunk uses preprocessor macros with no type safety. Overlapping masks, wrong shifts, duplicate names, or stale generated values are not detected until consumers exercise affected register programming.
- Many values are full-width masks such as `0xFFFFFFFFL`; consumers must still apply the matching shift/mask convention correctly and avoid sign/width assumptions when composing 32-bit register values.
- Address fields are split across low/high registers with narrow high masks. Incorrect pairing of `LO32` and `HI32` macros can silently truncate logical or physical page numbers.
- Invalidation request bits affect TLB/cache coherency. Misusing `PER_VMID_INVALIDATE_REQ`, page-table-level invalidation bits, or range fields can leave stale translations or over-flush unrelated address spaces.
- Several names differ only by index (`CONTEXT10` vs `CONTEXT1`, `ENG10` vs `ENG1`). Mechanical search/replace and hand-written tables are easy places to introduce wrong macro references.
- Address-block comments are nonsemantic to C but important for generated-header structure. Moving definitions across them would mislead reviewers and may break scripts that parse generated headers by block.
- This chunk ends immediately before a new address block. A chunk merge must avoid attributing `MMUTCL2_TRANSLATION_BYPASS_BY_VMID` and following PSP/IOMMU controls to this range.

## Unresolved Cross-Chunk References

- The full `MMVM_L2_PROTECTION_FAULT_CNTL2` register starts before line 4847, so its shift definitions and first masks are outside this chunk.
- Earlier chunks likely contain the beginning of the MMHUB L2 protection-fault/control section, the include guard, and the first address-block declarations needed for complete file-level structure.
- The next chunk begins with `// addressBlock: mmhub_mmutcl2_mmvml2pspdec` and continues with translation bypass, IOMMU, and fault-control macros that are not part of this requested range.
- Corresponding `mmhub_3_0_1_offset.h`, default-value headers, and AMDGPU MMHUB/GMC source files are needed to identify register addresses, reset values, access sequencing, and concrete call sites.
- Hardware semantics for fields such as `FLUSH_TYPE`, `PAGE_TABLE_LEVEL`, `BANK_SELECT`, `LOCAL_SYSMEM_APERTURE_CNTL`, `MTYPE`, and performance `PERF_SEL` event IDs are not defined in this mask header slice.
