## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`

This chunk is a generated AMDGPU register bitfield header for MMHUB 2.0.0. It defines `#define` constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible portion covers MMHUB address-translation/cache control, virtual-memory L2 control, VM context setup, invalidation engines, performance counters, SR-IOV VF framebuffer partitioning, MARC relocation windows, and IOMMU/PCIe ATS controls.

Important symbol groups:
- `MM_ATC_L2_*`: ATC L2 cache data/control/status fields, including cache validity, VMID mode, invalidation delay, parity status, clock gating, memory light-sleep, and SDP port clock enables.
- `MMVM_L2_*`: MM VM L2 cache control/status/fault handling. Key fields include cache enable, fragment processing, endian swap modes, PDE/PTE cache behavior, invalidate controls, parity controls, identity aperture ranges, protection fault status/address/default address, and clock-gating controls.
- `MMVM_CONTEXT{0..15}_CNTL`: repeated per-context VM control fields for enabling contexts, page-table depth/block size, retry behavior, and interrupt/default handling for range, dummy-page, PDE0, valid, read, write, and execute protection faults.
- `MMVM_CONTEXTS_DISABLE`: bitmask fields for disabling VM contexts 0 through 15.
- `MMVM_INVALIDATE_ENG{0..17}_{SEM,REQ,ACK,ADDR_RANGE_*}`: repeated invalidation engine semaphore, request, acknowledgement, and address-range fields. Requests include per-VMID invalidation, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, fault-status clearing, logging, and 4K-only invalidation.
- `MMMC_VM_L2_PERFCOUNTER{0..7}_CFG`, `MMMC_VM_L2_PERFCOUNTER_RSLT_CNTL`, `MMMC_VM_L2_PERFCOUNTER_{LO,HI}`: performance counter selection, mode, enable/clear, result control, and counter/compare fields.
- `MMMC_VM_FB_SIZE_OFFSET_VF{0..31}`: repeated SR-IOV virtual-function framebuffer size and offset fields.
- `MMMC_VM_MARC_*`: MARC base, relocation, length, enable, and readonly fields for four regions.
- `MMVM_IOMMU_*` and `MMVM_PCIE_ATS_*`: IOMMU enable/performance optimization and PCIe ATS/STU/ATC enable fields. The chunk ends mid-definition at `MMVM_PCIE_ATS_C`, so later ATS VF definitions are not visible.

Dependencies are purely preprocessor-level: this header does not include code, types, functions, or other headers in the visible chunk. It is intended to be consumed by AMDGPU driver C code that performs MMIO register read-modify-write operations using these masks and shifts alongside companion register address headers.

Integration role: these constants are the ABI-like contract between driver code and GPU hardware registers. They let higher-level MMHUB/VM code configure GPU virtual memory, issue TLB/cache invalidations, decode fault status, manage SR-IOV VF address windows, and control ATS/IOMMU behavior without embedding numeric bit positions at call sites.

Risks:
- Incorrect masks or shifts can silently program hardware incorrectly; many fields control VM fault behavior, invalidation, cache state, and SR-IOV isolation.
- Repeated per-context and per-engine definitions are highly mechanical, making copy/paste or generator errors hard to notice by inspection.
- Some masks use high bits such as `0x80000000L`; consumers should use unsigned-width-safe operations where needed.
- The chunk is partial: it starts after a truncated macro name and ends inside another macro group, so header guards, includes, licensing, full register coverage, and any generator metadata are unavailable here.

Study notes: read these definitions as register-field metadata, not executable logic. The main structure is by hardware `addressBlock` comments, then by register, then by fields. For any use site, pair a field’s `_MASK` with its `_SHIFT`; do not assume contiguous field width without checking the mask. Repetition across contexts, invalidation engines, VFs, and MARC windows suggests driver code may index companion register-address tables while using these identical field layouts.
