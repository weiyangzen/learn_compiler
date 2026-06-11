# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_vm.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_vm.c`
- Purpose: main VM subsystem for PowerVR contexts, GPU virtual-address mappings, firmware memory-context objects, heap queries, and GPUVA/MMU coordination.
- Important symbols: `struct pvr_vm_context`, `struct pvr_vm_bind_op`, `pvr_vm_create_context()`, `pvr_vm_map()`, `pvr_vm_unmap*()`, `pvr_vm_unmap_all()`, `pvr_find_heap_containing()`, `pvr_vm_find_gem_object()`.
- Dependencies: DRM GPUVM/exec/GEM infrastructure, PVR MMU, GEM, firmware-object helpers, heap constants, UAPI query structures.
- Integration role: owns per-process/per-kernel address spaces; validates ranges, pins GEM backing, drives MMU map/unmap operations, and exposes heap/static-data metadata to userspace.
- Risks: userspace mappings are restricted to defined heaps while kernel VM is exempt; map/unmap correctness depends on GPUVA split/remap callbacks; lifetime is subtle because `drm_gpuvm_put()` eventually frees the enclosing `pvr_vm_context`.
- Study notes: `dummy_gem.resv` is used as a shared reservation object for private BOs, and userspace VM creation allocates a firmware-visible `rogue_fwif_fwmemcontext`.
