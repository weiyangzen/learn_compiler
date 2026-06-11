# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_flat_memory.c

Source group: `group-001370-222100209a5e`
Grouped report: `Docs/researches/groups/group-001370-222100209a5e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_flat_memory.c`
- Purpose: initializes per-process GPU flat-memory apertures: LDS, scratch, GPUVM, and reserved CWSR/IB regions, with generation-specific address layouts.
- Important symbols: `kfd_init_apertures`, helpers `kfd_init_apertures_vi`, `kfd_init_apertures_v9`, `kfd_init_apertures_v12`; constants/macros for aperture construction such as `MAKE_GPUVM_APP_BASE_VI`, `MAKE_LDS_APP_BASE_V9`, `SVM_USER_BASE`, `SVM_CWSR_BASE`, `SVM_IB_BASE`.
- Dependencies/configuration: depends on KFD topology enumeration, process-device creation, amdgpu reserved VA macros, and generation checks via `asic_type`/`KFD_GC_VERSION`.
- Integration role: prepares `kfd_process_device` address-space metadata that later feeds SH_MEM base programming, SDMA VM setup, trap handler placement, and userspace ABI-visible aperture values.
- Risks: 32-bit processes get all apertures zeroed here, so visible support is effectively 64-bit only. The generation split is coarse: pre-v9 uses VI-style synthetic apertures, v9+ uses different hole placement, and v12.1+ reuses GMC-provided shared/private apertures.
- Study notes: the long file header explains the hardware address model; the executable part is much smaller and mainly chooses one of three aperture-layout strategies.
