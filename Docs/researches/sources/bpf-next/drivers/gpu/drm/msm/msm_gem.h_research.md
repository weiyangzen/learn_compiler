# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_gem.h

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gem.h`
- Purpose: internal GEM/VM/VMA API and structure definitions.
- Important symbols: `struct msm_gem_vm`, `struct msm_gem_vma`, `struct msm_gem_object`, `struct msm_gem_submit`, lock helpers (`msm_gem_lock*`, `msm_gem_lock_vm_and_obj()`), purgeability helpers, and exported prototypes for mapping/pinning/vmap/submit paths.
- Dependencies: `drm_gpuvm`, `drm_exec`, scheduler types, MMU abstractions, fence context types, and `msm_drv.h`.
- Integration role: the semantic contract for MSM memory management. It documents managed vs userspace-managed VMs, VMA lifetime, object state fields, and submit BO tracking.
- Risks: many invariants are only enforced by comments and helper usage. Misunderstanding `vma_ref`, `madv`, `pin_count`, or VM-managed vs user-managed behavior will create lifetime bugs.
- Study notes: the comments on `struct msm_gem_vm` and `struct msm_gem_object` are key to understanding why this driver layers `drm_gpuvm_bo`/`drm_gpuva` over GEM objects.
