## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for the GC 11.5.0 graphics core. It defines `#define` constants for register field shifts and masks, not executable logic. The visible section covers GCVM address/range programming, VM/L2/ATC/TLB performance counters, shader-stage program resources, compute dispatch state, and command processor ring/interrupt/control fields.

Important symbol families:

- `GCVM_INVALIDATE_ENG*_ADDR_RANGE_*`: logical page address range fields for invalidation engines 7-17, with low registers splitting `S_BIT` and lower address bits and high registers carrying upper 5 bits.
- `GCVM_CONTEXT*_PAGE_TABLE_{BASE,START,END}_ADDR_*`: per-context page table base/start/end logical page fields for contexts 0-15.
- `GCVM_L2*_PTE_CACHE_FRAGMENT_SIZES`: fragment-size and bank-select fields for global and per-context L2 PTE cache sizing.
- `GCVML2_*`, `GCMC_VM_L2_*`, `GCUTCL2_*`, `GC_ATC_L2_*`, `GCL2TLB_*`: performance counter select/config/result fields, including enable, clear, mode, compare, and result selection masks.
- `GCVM_PCIE_ATS_CNTL`, `GCUTCL2_TRANSLATION_BYPASS_BY_VMID`, `GCVM_IOMMU_*`, `GCUTC_*`: ATS/IOMMU/translation fault control fields.
- `SPI_SHADER_*_{PS,GS,HS,ESGS,LSHS}`: shader program address, resource, checksum, user data, request control, accumulator, meshlet, and stage-specific configuration masks.
- `COMPUTE_*`: compute dispatch dimensions, program addresses/resources, VMID, CU/thread-management masks, relaunch state, user data, request control, and dispatch tunnel/end fields.
- `CP_*`, `CPC_*`, `CPG_*`, `CPF_*`: command processor CU masks, ring buffer control/base/read/write pointers, VMID mapping, doorbell ranges, interrupt enable/status, UTCL1 error/control, power, priority, ECC, and fatal-error fields.

Dependencies are purely preprocessor-level: users include this header to build register values with matching shift/mask constants. The header depends on companion register-address headers or driver code to provide actual MMIO register offsets and read/write helpers. This file itself defines no types, functions, enums, or include guards in the visible chunk.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code can compose register writes by shifting values according to `__SHIFT` and masking with `__MASK`, ensuring the bit layout used by AMDGPU matches GC 11.5.0 hardware. The repeated per-context, per-stage, and per-ring definitions suggest it supports both graphics and compute setup paths, GPU VM management, performance counter programming, interrupt handling, and queue/ring initialization.

Risks:

- Constants must exactly match hardware documentation; a wrong mask or shift can silently program invalid MMIO state.
- Many fields are repeated with small naming differences, so copy/paste mistakes are hard to detect manually.
- Some registers expose privileged behavior: VM bypass, IOMMU enable, PTE permission ignore, interrupt control, ring execution, doorbell ranges, and fatal-error handling.
- Widths vary significantly: some high address fields are only `0xFF`, `0xFFFF`, 4 bits, or 5 bits, so callers must not assume full 64-bit high halves.
- Mask literals use `L`; consumers should avoid signed-width surprises and use the project’s established register macros/types.

Study notes: treat this file as generated hardware metadata, not hand-authored policy. To understand actual behavior, search for call sites using specific families such as `COMPUTE_PGM_RSRC1__`, `SPI_SHADER_PGM_RSRC2_PS__`, `CP_RB_CNTL__`, or `GCVM_CONTEXT0_PAGE_TABLE_BASE_ADDR_LO32__`. The most useful reading path is to pair this mask header with the corresponding register-offset header and then inspect AMDGPU setup code that writes those registers.
