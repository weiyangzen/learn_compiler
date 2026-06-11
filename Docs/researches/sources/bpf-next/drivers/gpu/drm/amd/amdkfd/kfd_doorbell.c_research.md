# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_doorbell.c

Source group: `group-001370-222100209a5e`
Grouped report: `Docs/researches/groups/group-001370-222100209a5e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_doorbell.c`
- Purpose: manages kernel and per-process doorbell apertures, including allocation, bitmap tracking, and `mmap` exposure of process doorbells to userspace.
- Important symbols: `kfd_doorbell_process_slice`, `kfd_doorbell_init/fini`, `kfd_doorbell_mmap`, `kfd_get_kernel_doorbell`, `kfd_release_kernel_doorbell`, `write_kernel_doorbell`, `write_kernel_doorbell64`, `kfd_get_process_doorbells`, `kfd_alloc_process_doorbells`, `kfd_free_process_doorbells`.
- Dependencies/configuration: depends on amdgpu doorbell BO allocation (`AMDGPU_GEM_DOMAIN_DOORBELL`), BAR index calculations, MES-specific process slice sizing, and per-process `qcm_process_device::doorbell_bitmap`.
- Integration role: DQM queue creation uses these doorbells for queue notification; process `mmap` turns the KFD-managed doorbell BO into a userspace write-only submission mechanism.
- Risks: `kfd_get_kernel_doorbell` sets the bitmap bit before checking `inx >= KFD_MAX_NUM_OF_QUEUES_PER_PROCESS`; if full, the visible code leaks or corrupts allocation state. Reserved doorbell masking for SOC15 is per-process and assumes the mirrored range convention stays valid.
- Study notes: keep track of two separate namespaces: kernel doorbells from the first reserved page, and per-process doorbells from BOs mapped to user space.
