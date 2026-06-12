# Chunk Research: chunk_2d007f3ff424_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`  
Line range: 9769-12378

## Scope

This chunk is a generated AMD GPU register shift/mask header segment for the GC 11.5.0 register set. It does not define functions, structs, enums, or executable logic. Its exported API is a dense set of C preprocessor constants named in the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, used by the AMDGPU driver to compose and decode MMIO register values.

The slice starts in the middle of the `GCVM_INVALIDATE_ENG7_ADDR_RANGE_HI32` definitions and ends in the middle of `CP_ECC_FIRSTOCCURRENCE_RING1`, so both boundaries require adjacent chunks for complete register coverage.

## APIs And Register Families

The visible macro API covers these register families:

- `GCVM_INVALIDATE_ENG7` through `GCVM_INVALIDATE_ENG17` address-range fields. The low 32-bit range registers expose `S_BIT` and `LOGI_PAGE_ADDR_RANGE_LO31`; high 32-bit registers expose `LOGI_PAGE_ADDR_RANGE_HI5`.
- `GCVM_CONTEXT0` through `GCVM_CONTEXT15` page table base, start, and end address fields. Base address halves use full 32-bit `PAGE_DIRECTORY_ENTRY` fields; start/end low halves use full 32-bit `LOGICAL_PAGE_NUMBER_LO32`; start/end high halves use a 4-bit `LOGICAL_PAGE_NUMBER_HI4`.
- Per-PF/VF PTE cache fragment sizing for global `GCVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and per-context `GCVM_L2_CONTEXT0` through `GCVM_L2_CONTEXT15`, with `L2_CACHE_SMALLK_FRAGMENT_SIZE`, `L2_CACHE_BIGK_FRAGMENT_SIZE`, and `BANK_SELECT` fields.
- GC VM, ATC L2, UTCL2, and GCL2TLB performance counter blocks. These include counter low/high result fields, select registers, mode registers, per-counter config registers, and result control registers.
- Shared VM/IOMMU controls: `GCVM_PCIE_ATS_CNTL`, `GCUTCL2_TRANSLATION_BYPASS_BY_VMID`, `GCVM_IOMMU_GPU_HOST_TRANSLATION_ENABLE`, `GCVM_IOMMU_CONTROL_REGISTER`, `GCVM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`, translation fault default page fields, and `GCUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL`.
- Shader program interface register masks under `gc_shdec`: pixel shader (`PS`), geometry/export shader (`GS`/`ESGS`/`ES`), hull/local shader (`HS`/`LSHS`/`LS`), and compute dispatch/program registers.
- Compute dispatch state: dispatch initiator flags, dimensions, start/restart coordinates, thread counts, program base, dispatch packet/scratch base, `COMPUTE_PGM_RSRC1/2/3`, VMID, resource limits, CU destination masks, static thread management for SE0-SE7, temp ring size, relaunch payloads, wave restore address, user data slots, dispatch tunnel/end, and reserved shader registers.
- Command processor registers under `gc_cppdec`: CU mask address/control, EOP queue wait, MGCG sync, CPC interrupt info/address/PASID, virtualization status, graphics error status, UTCL1 controls/errors, AQL status, ring buffer base/control/read/write pointer registers, privilege/interrupt controls, device/priority/fatal error registers, VMID registers, process quantum, doorbell ranges, per-ring interrupt controls/status, power clock halt controls, and first ECC occurrence fields.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is the generated declaration order:

1. GCVM invalidation and context address macros finish the virtual-memory context map.
2. L2/PTE cache fragment and performance counter address blocks define instrumentation fields.
3. VM/IOMMU/translation-assist controls bridge into shader control registers.
4. Shader program resource fields define graphics and compute state programming layouts.
5. Command processor and ring-buffer fields define queue, interrupt, error, doorbell, and power-management register layouts.

Consumers supply these constants to bitfield helpers, shifts, masks, register programming macros, or direct MMIO read/modify/write code elsewhere. This header itself performs no masking operation, validation, or register access.

## State

The chunk represents hardware register state symbolically. Important state groups visible here include:

- GPUVM invalidation engine logical page address ranges and per-VMID/context page-table bounds.
- L2, ATC, UTCL2, and TLB performance counter selection, compare modes, enable/clear bits, and counter result registers.
- Translation policy state, including ATS enable, IOMMU enable, translation bypass/GPA-mode VMID masks, and default physical page behavior on translation faults.
- Shader pipeline state for resource allocation, program base addresses, user data SGPR payloads, request throttling, trap flags, checksum fields, CU enable masks, wave limits, LDS sizing, exception enables, WGP mode, memory ordering, and forward-progress controls.
- Compute dispatch state for grid dimensions, workgroup thread counts, packet/scratch addresses, CU scheduling/static thread management, relaunch/wave restore, user data, and dispatch completion.
- Command processor state for ring buffer configuration, read/write pointers, VMID binding, doorbell ranges, queue privileges, interrupts/status, UTCL1 error handling, fatal/error status, ECC first occurrence, and clock halt controls.

All state is external hardware state. The header only names bit positions and masks; it does not allocate storage.

## Dependencies

This chunk depends on the surrounding generated register header contract:

- The include guard, file-level comments, generator provenance, and any shared helper macros are outside this line range.
- Register offset definitions are expected in sibling headers such as `gc_11_5_0_offset.h`; this chunk only supplies field shifts and masks.
- Downstream C code depends on the naming convention remaining stable so macros can pair with register offsets and AMDGPU helper APIs such as `REG_SET_FIELD`, `REG_GET_FIELD`, or explicit `FIELD_PREP`-style operations.
- Numeric constants use `L` suffixes and are intended as compile-time integer constants usable in preprocessor expressions, switch data, and register-value composition.
- The register names and field names are hardware ABI details; correctness depends on AMD's generated register database, not on local handwritten logic.

## Risks

- The chunk starts after the low half of `GCVM_INVALIDATE_ENG7_ADDR_RANGE_LO32`; merged research must recover that boundary from the previous chunk.
- The chunk ends before `CP_ECC_FIRSTOCCURRENCE_RING1__OBSOLETE_MASK`, so this report has an incomplete final register definition.
- Many repeated per-context, per-counter, per-shader-stage, and per-ring definitions differ only in small field names or masks. Manual edits or searches are prone to off-by-one context/ring mistakes.
- Field widths vary by register even when names look similar. For example, some high address halves are 4, 5, 8, 16, or 32 bits depending on the register family.
- Some registers expose broad `0xFFFFFFFFL` data fields while adjacent controls expose sparse high-bit flags. Treating all macros as full-width payloads would corrupt reserved bits.
- Interrupt enable/status masks for general `CP_INT_CNTL`/`CP_INT_STATUS` and per-ring variants have overlapping but non-identical field sets; code should not assume ring0, ring1, and global interrupt layouts are interchangeable.
- Several fields are labeled reserved or obsolete. They remain exported as masks, but consumers should avoid assigning behavioral meaning without checking the hardware documentation and adjacent driver usage.
- Because this is generated hardware ABI data, regenerating from a different register source can create broad textual churn with behavioral impact despite no C control-flow changes.

## Unresolved Cross-Chunk References

- Previous chunk: completes earlier GCVM invalidation engines and contains the missing low-half definition for `GCVM_INVALIDATE_ENG7_ADDR_RANGE_LO32`.
- Next chunk: completes `CP_ECC_FIRSTOCCURRENCE_RING1` and continues into subsequent GC/CP register families.
- Whole-file context is needed to identify the include guard, generation source, and full address-block order.
- Offset/header pairing is outside this chunk; a merged per-file report should connect these shift/mask macros to the corresponding register offset definitions in sibling generated headers.
- Actual AMDGPU call sites that program these fields are not visible here and must be researched in driver source files that include this header.
