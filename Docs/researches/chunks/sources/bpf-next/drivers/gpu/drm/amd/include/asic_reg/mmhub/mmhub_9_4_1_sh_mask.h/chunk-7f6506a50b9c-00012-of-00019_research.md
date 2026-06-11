## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB ASIC register field header. It defines bit `__SHIFT` and `__MASK` constants for MMHUB 9.4.1 registers, mainly virtual memory invalidation, VM context page-table bounds, shared PF/VC/HV decode registers, performance counters, and DAGB read/write arbitration controls.

Important visible symbol groups:

- `VML2VC0_VM_INVALIDATE_ENG*_REQ`, `*_ACK`, `*_ADDR_RANGE_LO32/HI32`: per-engine VM/TLB invalidation request, acknowledgement, and address-range fields for engines 0-17. Request fields include VMID mask bits, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, and protection-fault status clearing.
- `VML2VC0_VM_CONTEXT{0..15}_PAGE_TABLE_BASE_ADDR_*`, `START_ADDR_*`, `END_ADDR_*`: per-VM-context page directory and logical page-number bounds. These expose full low 32-bit fields plus small high-bit fields, suggesting callers must combine LO/HI registers carefully.
- `VMSHAREDPF0_*`: shared PF memory aperture, PCI/MMIO, DRAM top, framebuffer offset, cacheable DRAM, local HBM, XGMI LFB, reset, and power/steering fields.
- `VMSHAREDVC0_*`: shared VC framebuffer/AGP/system aperture and L1 TLB control fields, including `ENABLE_L1_TLB`, system access mode, advanced driver model, memory type, and `ATC_EN`.
- `VMSHAREDHV0_*`: hypervisor/SR-IOV-oriented fields for VF framebuffer size/offset, IOMMU enable/perf options, PCIe ATS controls for PF and VFs 0-15, MARC base/relocation/length windows, clock gating, active function ID, and XGMI GPUIOV enable bits.
- `ATCL2PFCNTR0_*`, `ATCL2PFCNTL0_*`, `VML2PL0_*`, `VML2PR0_*`: ATC L2 and VM L2 performance counter data/config/result-control fields.
- `DAGB5_*`: read/write client and virtual-channel arbitration controls. Repeated client registers `RDCLI0..15` and `WRCLI0..15` share fields such as virtual channel, TLB-credit checking, urgency thresholds, max/min bandwidth, OSD limiter, and max outstanding. Additional controls cover DAGB enable, jump-ahead, clock gating, GMI credits, per-VC burst/lazy timers, pending/busy status, and TLB credits.

Dependencies are purely preprocessor-level: this header exports constants consumed by C code or register helper macros elsewhere. It contains no functions, types, includes, or runtime logic in the visible chunk. Integration depends on exact naming alignment with companion register-offset headers and AMDGPU register access helpers.

Risks are mostly correctness and hardware-contract risks. A wrong mask/shift silently writes the wrong hardware bits, which can break VM invalidation, page-table aperture programming, SR-IOV isolation, ATS/IOMMU behavior, or arbitration QoS. The chunk begins mid-line with a truncated-looking `VM_INVALIDATE_ENG7_REQ__INVALIDATE_L2_PDE0__SHIFT`, so this partial view cannot confirm file integrity around the boundary. The heavy repetition across engines, contexts, VFs, clients, and read/write paths makes copy-generation errors hard to spot manually.

Study notes: treat this file as an ASIC register ABI surface, not ordinary application code. When reading users, identify the register block prefix first (`VML2VC0`, `VMSHAREDPF0`, `VMSHAREDHV0`, `DAGB5`) and then verify both the mask width and shift position. For multi-register addresses, note the visible split between LO32 and HI fields; callers must preserve alignment and high-bit limits implied by masks such as `0x0000000F`, `0x0000001F`, or `0x000FFFFF`.
