# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_vm_types.h

Source group: `group-001845-2ee48e6680d9`
Grouped report: `Docs/researches/groups/group-001845-2ee48e6680d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vm_types.h`
Purpose: core data-model header for Xe VM/VMA state. It defines the layout and flags for `xe_vm`, `xe_vma`, operation structs, memory attributes, and work/error-injection flags.

Important symbols/configuration: VMA flag bits (`XE_VMA_*`), `struct xe_vma_mem_attr`, `struct xe_vma`, `struct xe_userptr_vma`, `struct xe_vm`, `struct xe_vma_op`, `struct xe_vma_ops`, and VM flag bits (`XE_VM_FLAG_*`). The comments document lock ownership for fields like `tile_present`, `tile_invalidated`, `rebind_list`, validation state, and fault lists.

Dependencies: DRM GPUVM/GPUSVM, drm_pagemap, dma-resv, TLB invalidation types, PT types, userptr types, device types.

Integration role: this is the authoritative schema for all VM-related runtime state. `xe_vm.c` and `xe_vm_madvise.c` are essentially behavior built on this data model.

Risks: many fields have subtle lifetime/locking rules, especially shared lists/unions, deferred destruction callbacks, and the split between VM-local, BO-local, and notifier-protected state. `skip_invalidation` is a transient madvise-side optimization bit, so persistent assumptions around it would be unsafe.

Study notes: the field comments are high-value. Read `struct xe_vm` alongside the implementation paths that touch `preempt`, `exec_queues`, `validation`, and `faults`; those substructures explain most of the locking and mode-specific behavior.
