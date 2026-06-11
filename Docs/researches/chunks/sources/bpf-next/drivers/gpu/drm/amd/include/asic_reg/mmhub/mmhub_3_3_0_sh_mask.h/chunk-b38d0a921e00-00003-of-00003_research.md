## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h`

Partial view of an AMD GPU MMHUB 3.3.0 register shift/mask header. This chunk contains only preprocessor constants, no executable code. It defines bit positions (`__SHIFT`) and bit masks (`_MASK`) for programming MMHUB/MMU/TLB-related hardware registers.

Purpose: provide register field metadata for AMDGPU driver code that builds or decodes 32-bit register values. The visible area covers VM context control, VMID invalidation engines, page table base/start/end fields, L2/TLB/cache/performance counter controls, aperture/system memory settings, PCI/ATS/IOMMU controls, and GPU virtual address translation assist registers.

Important symbols and configuration:
- `MMVM_CONTEXT8_CNTL` through `MMVM_CONTEXT15_CNTL`: repeated per-context controls for enabling VM contexts, page table depth/block size, retry behavior, and protection fault interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute faults.
- `MMVM_CONTEXTS_DISABLE`: bit-per-context disable mask for contexts 0-15.
- `MMVM_INVALIDATE_ENG{0..17}_SEM`: one-bit semaphore fields for each invalidate engine.
- `MMVM_INVALIDATE_ENG{0..17}_REQ`: invalidation request fields including per-VMID invalidate bits, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, protection fault status address clearing, and 4K-only invalidation.
- `MMVM_INVALIDATE_ENG{0..17}_ACK`: per-VMID acknowledge and semaphore status fields.
- `MMVM_INVALIDATE_ENG{0..17}_ADDR_RANGE_{LO32,HI32}`: logical page address range fields for scoped invalidations.
- `MMVM_CONTEXT{0..15}_PAGE_TABLE_BASE_ADDR_{LO32,HI32}`: page directory entry base address halves.
- `MMVM_CONTEXT{0..15}_PAGE_TABLE_START_ADDR_{LO32,HI32}` and `END_ADDR_{LO32,HI32}`: logical page number range bounds.
- `MMVM_L2*_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES`: L2 cache fragment size and bank selection fields, global and per-context.
- Performance counter groups for `MMMC_VM_L2`, `MMUTCL2`, `MM_ATC_L2`, and `MML2TLB`: config fields for event select ranges, mode, enable, clear, result control, counter low/high, compare values.
- Shared/aperture controls: `MMVM_PCIE_ATS_CNTL`, `MMMC_VM_NB_*`, `MMMC_VM_FB_*`, `MMMC_VM_SYSTEM_APERTURE_*`, `MMMC_VM_APT_CNTL`, local FB/sysmem address ranges, and clock/power controls.
- Virtualization/IOMMU/translation assist fields: `MMMC_SHARED_*`, `MMUTCL2_TRANSLATION_BYPASS_BY_VMID`, `MMVM_IOMMU_*`, `MMUTC_TRANSLATION_FAULT_CNTL*`, `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_*`, and `MM_ATC_L2_IOV_MODE_CNTL`.

Dependencies: this header depends only on the C preprocessor. It is meant to be included by AMDGPU MMHUB/MMU implementation code alongside corresponding register offset headers. The constants are ABI-like hardware definitions: callers combine masks and shifts with register access helpers, but no helper macros are visible in this chunk.

Integration role: driver code uses these definitions to program hardware registers without hard-coded magic numbers. The repeated context and invalidate-engine families suggest loops or indexed register tables elsewhere map context/engine numbers to register addresses, while this file supplies field encodings.

Risks:
- Values are hardware-contract constants; any incorrect mask or shift can silently misprogram VM translation, invalidation, protection fault routing, or performance counters.
- Many repeated blocks differ only by index, so copy/paste drift is a real maintenance risk.
- Partial chunk begins mid-definition (`1000L`), so context before `MMVM_CONTEXT7_CNTL` is unavailable.
- Masks use `L` suffix; consumers should ensure register operations use appropriate unsigned-width types to avoid sign/width surprises on unusual build targets.

Study notes:
- Most fields are conventional 32-bit packed register fields: `(value << SHIFT) & MASK`.
- VM contexts are 0-15; invalidate engines are 0-17 in this chunk.
- Address fields are split into low/high 32-bit registers, but some high fields expose only 4 or 5 meaningful bits.
- Fault-control fields distinguish interrupt enable from default behavior for each protection-fault category.
- Performance counter blocks share the same layout across multiple MMHUB sub-blocks, useful when comparing instrumentation support.
