# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_mmu.h

Source group: `group-001769-6a0319748bbb`
Grouped report: `Docs/researches/groups/group-001769-6a0319748bbb_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_mmu.h`
- Purpose: public MMU/VM interface for the Panthor DRM driver.
- Important symbols/configuration:
  - Exposes lifecycle hooks: `panthor_mmu_init/unplug/pre_reset/post_reset/suspend/resume`.
  - Exposes VM operations: map/unmap, VA allocation, sync and async VM_BIND creation/execution, heap pool access, state queries (`panthor_vm_has_unhandled_faults`, `panthor_vm_is_unusable`).
  - `PANTHOR_VM_KERNEL_AUTO_VA` is the sentinel for kernel-managed auto VA allocation.
- Dependencies/integration:
  - Shared by scheduler, GEM/kernel-BO, and ioctl-facing code.
  - Uses forward declarations to avoid pulling large DRM internals into dependents.
- Risks/study notes:
  - Header declares `panthor_vm_add_bos_resvs_deps_to_job()` and `panthor_vm_add_job_fence_to_bos_resvs()` but their implementations are not visible in this subset; consumers must rely on definitions elsewhere.
  - Good entry point for understanding which MMU services other Panthor modules consume.
