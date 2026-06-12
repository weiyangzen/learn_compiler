# Chunk Research: chunk_11bedd40ca08_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 14603-17264

## Scope and Role

This chunk is a generated AMD GC 11.0.3 register shift/mask header slice. It exposes C preprocessor constants for bitfield positions (`__SHIFT`) and already-shifted masks (`_MASK`) used by AMDGPU code when composing, decoding, or updating GPU MMIO register values.

The range starts inside the `gc_gcvml2vcdec` address block, at the first visible fields for `GCVM_INVALIDATE_ENG2_ADDR_RANGE_LO32`, and then covers complete groups for GCVM invalidation address ranges, per-context page table bounds, VM L2/performance counters, PSP/IOMMU/MARC virtual-memory controls, shader-program resource registers, compute dispatch state, and the beginning of command processor (`gc_cppdec`) masks. It ends in the middle of `CP_RB0_CNTL`, so adjacent chunks are required for complete CP ring-buffer control coverage.

## Visible APIs and Data Definitions

The visible API is entirely macro-based. There are no functions, structs, enums, typedefs, or executable statements in this range.

- `GCVM_INVALIDATE_ENG2_ADDR_RANGE_*` through `GCVM_INVALIDATE_ENG17_ADDR_RANGE_*` define invalidation address-range fields for engines 2-17. Low halves contain `S_BIT` and low logical-page-address bits; high halves contain `LOGI_PAGE_ADDR_RANGE_HI5`.
- `GCVM_CONTEXT0_PAGE_TABLE_*` through `GCVM_CONTEXT15_PAGE_TABLE_*` define base, start, and end page-table address fields. Base registers expose full 32-bit low/high page-directory entries, while start/end high registers expose 4 high logical-page-number bits.
- `GCVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and context-specific `GCVM_L2_CONTEXT0` through `GCVM_L2_CONTEXT15` variants define small-fragment size, big-fragment size, and bank-select fields for per-PF/VF PTE cache behavior.
- L2 and ATC/TLB performance counter readout blocks define low/high counter fields for `GCVML2`, `GCMC_VM_L2`, `GCUTCL2`, `GC_ATC_L2`, and `GCL2TLB`. Some high registers pack `COUNTER_HI` with a `COMPARE_VALUE`.
- Performance selector/configuration blocks define `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `CNTR_MODE`, `ENABLE`, `CLEAR`, `START_TRIGGER`, `STOP_TRIGGER`, `ENABLE_ANY`, `CLEAR_ALL`, and `STOP_ALL_ON_SATURATE` fields for VM L2, UTCL2, ATC L2, and GCL2TLB counters.
- `GCUTCL2_TRANSLATION_BYPASS_BY_VMID`, `GCVM_IOMMU_*`, and `GCUTC_TRANSLATION_FAULT_CNTL*` define VMID translation bypass/GPA mode, IOMMU enable/performance/MMIO control, default physical page address, and default IO/SPA/snoop fault behavior.
- `GCMC_VM_MARC_*` defines 16 indexed MARC regions with split base, relocation, length, and PF/VF mapping registers. Low base/reloc/length fields start at bit 12, high halves expose 20 upper bits, reloc low registers also contain enable and readonly flags, and mapping registers pack enabled VFs plus a PF enable bit.
- `GCUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL` defines a one-bit enable field for GPUVA/VMID translation assistance.
- `SPI_SHADER_*` masks cover shader-program setup for pixel shader (`PS`), geometry shader (`GS`), hull shader (`HS`), and associated ES/LS bridge registers. These include program base low/high, checksum, `PGM_RSRC1/2/3/4`, 32 user-data slots for PS/GS/HS, user-data address pairs for GS/HS, request-control registers, user accumulators, GS meshlet dimensions, and meshlet export allocation.
- `COMPUTE_*` masks cover compute dispatch and kernel state: dispatch initiator flags, dimensions/start/restart/thread counts, pipeline/perf enable bits, program and dispatch packet addresses, scratch base, resource registers, VMID, resource limits, destination/static thread management per shader engine, temporary-ring sizing, thread trace enable, dispatch IDs, request control, accumulators, program resource 3, DDID, checksum, dispatch interleave, relaunch, wave restore address, user data 0-15, dispatch tunnel/end, and reserved/nowhere data registers.
- `gc_cppdec` begins at `CP_CU_MASK_ADDR_LO` and includes CU mask address/control, EOP queue wait timing, CPC MGCG sync timing, CPC interrupt info/address/PASID, virtualization status, CP graphics error bits, CPG/CPC/CPF UTCL1 controls, AQL SMM status, ring buffer base registers, and the first half of `CP_RB0_CNTL`.

Each register field follows the generated convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the shifted mask to apply to a 32-bit register value.

## Control Flow

There is no local control flow. At compile time, the preprocessor substitutes these constants into driver code. At runtime, consumers typically use them through AMDGPU register helper macros to:

- extract fields from an MMIO register with mask-and-shift operations;
- compose register values from validated field values;
- update one field while preserving unrelated register bits;
- poll status bits or clear/enable control bits according to hardware sequencing implemented elsewhere.

The implied runtime flows are outside this header. VM code may program page-table base/start/end ranges, per-VMID translation behavior, invalidation ranges, and IOMMU/MARC state. Perf code may configure selectors, clear or enable counters, start/stop collection, and read low/high counter pairs. Graphics and compute setup code may program shader resources, user SGPR data, dispatch dimensions, scratch/ring addresses, thread scheduling controls, and CP queue state.

## State and Hardware Semantics

The macros describe hardware register state, not software-owned storage.

- GCVM context registers represent persistent virtual-memory state: page table root addresses, legal virtual page bounds, per-context L2 fragment controls, VMID translation bypass/GPA mode, IOMMU enablement, fault-default physical page handling, and MARC remap regions.
- Invalidation range registers define the address bounds used by VM invalidate engines. Their matching acknowledge/control registers are mostly outside this chunk, so this slice does not show the full invalidate protocol.
- Performance counter registers contain live or latched hardware counter state plus configuration state. Several families repeat the same layout: selection fields choose event ranges, mode fields choose counting/comparison behavior, result-control fields select counters and define trigger/clear/stop behavior, and readout registers expose counter low/high halves.
- Shader resource registers encode GPU execution resources and behavior: VGPR/SGPR counts, priority, float/IEEE/debug modes, scratch and trap enablement, exception masks, LDS/shared VGPR sizing, CU enable masks, wave limits, instruction prefetch size, and trap/image-operation flags.
- User-data and accumulator registers are opaque 32-bit payload/contribution fields consumed by shader stages or compute kernels according to the command stream ABI.
- Compute dispatch registers represent persistent per-dispatch and per-kernel state: launch dimensions, workgroup/thread counts, dispatch packet/scratch/program addresses, static thread allocation by shader engine, VMID, TMPRING size, relaunch state, and request throttling/grouping policy.
- CP/CPC/CPF registers expose command processor and micro-engine state: interrupt address/PASID metadata, virtualization status, UTCL1 cache/TLB behavior, error-source bits for graphics pipeline clients, and ring-buffer control/base state.

Many fields are one-bit controls with possible side effects (`ENABLE`, `CLEAR`, `INVALIDATE`, `DROP_MODE`, `FORCE_SNOOP`, `IGNORE_PTE_PERMISSION`, `FORCE_NO_EXE`, `RB_EXE`, `KMD_QUEUE`). The header supplies bit positions only; write ordering, reset values, legal values, and side effects must be resolved from call sites or the hardware programming guide.

## Dependencies

- This slice depends on the rest of `gc_11_0_3_sh_mask.h` for complete register families. The first visible register group is missing its comment/header line from the previous chunk, and the final `CP_RB0_CNTL` group continues after this range.
- Consumers need the paired GC 11.0.3 address/header definitions, usually the generated `_d.h` or equivalent register-offset headers in the same ASIC register tree. This `_sh_mask` file only defines fields, not MMIO addresses.
- Driver code typically consumes these masks through AMDGPU/DRM register helpers and packet-building code rather than by including this file as a standalone API.
- Correct interpretation depends on GCVM, UTCL2, ATC L2, shader (`SPI`), compute, and command processor hardware specifications. Numeric masks do not encode value enums, legal ranges, sequencing constraints, or register access restrictions.
- Several repeated families depend on index agreement with hardware instances: VM contexts 0-15, MARC regions 0-15, invalidate engines 0-17 across adjacent chunks, shader-engine static thread-management registers, and ring-buffer variants.

## Risks and Invariants

- Shift/mask constants are low-level hardware ABI. A one-bit error can corrupt address translation, invalidate the wrong VM range, misprogram shader resources, miscount performance events, or break command processor ring setup.
- Address-like fields omit low bits in several places (`ADDR_LO` at bit 2, MARC base/reloc/length low fields at bit 12, shader/compute high halves with limited masks). Callers must respect the implied alignment and split-address layout.
- Context and engine families are repetitive but not interchangeable. Code generation or manual use must keep the numeric suffix aligned with the intended VM context, invalidate engine, MARC region, shader stage, or shader engine.
- Performance counter clear/enable/start/stop fields are adjacent to selector fields. Incorrect read-modify-write handling can accidentally clear counters, leave all counters enabled, or stop collection on saturation unexpectedly.
- Security-sensitive fields appear in this chunk: IOMMU enablement, translation bypass by VMID, GPA mode, fault default address attributes, MARC readonly/enable flags, CP PASID bypass, TMZ ring controls, `IGNORE_PTE_PERMISSION`, and `FORCE_NO_EXE`. Misuse can affect isolation or memory-access permission behavior.
- Shader resource fields have implicit range constraints that are not represented by macros. Callers must validate VGPR/SGPR counts, LDS sizes, user SGPR counts, exception masks, wave limits, CU masks, and shared VGPR counts before composing register values.
- `CP_GFX_ERROR` is a dense error-source bitmap with reserved gaps. Consumers must avoid treating it as a contiguous enum and must preserve or handle reserved bits according to hardware rules.
- The range ends before the rest of `CP_RB0_CNTL` masks. Any analysis that only sees this chunk would miss fields such as `MIN_AVAILSZ`, `MIN_IB_AVAILSZ`, `CACHE_POLICY`, `RB_VOLATILE`, `RB_NO_UPDATE`, `RB_EXE`, `KMD_QUEUE`, and `RB_RPTR_WR_ENA` masks.

## Unresolved Cross-Chunk References

- The preceding chunk contains the `//GCVM_INVALIDATE_ENG2_ADDR_RANGE_LO32` comment line, earlier invalidate engines 0-1, and the preceding invalidate acknowledge/control context for engines 0-17.
- The broader `gc_gcvml2vcdec` block began before this chunk at line 13342; earlier VM L2 control, invalidate request, and acknowledge definitions are outside this range.
- The following chunk continues `CP_RB0_CNTL` after `RB_NON_PRIV_MASK` and then defines related `CP_RB_CNTL`, read-pointer write/address, buffer-size masks, and later command processor registers.
- Address definitions for every register named here are outside this `_sh_mask` slice and must be paired from GC 11.0.3 register address headers for actual MMIO access.
- Runtime sequencing, locking, validation, and polling behavior for VM invalidation, IOMMU/MARC setup, performance collection, shader dispatch, compute launch, CP interrupt/error handling, and ring-buffer programming are implemented in AMDGPU call sites outside this generated header.
