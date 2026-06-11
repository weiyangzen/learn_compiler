# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_vm.h

Source group: `group-001845-2ee48e6680d9`
Grouped report: `Docs/researches/groups/group-001845-2ee48e6680d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vm.h`
Purpose: public VM/VMA interface for the Xe driver. It exposes creation, lookup, binding, rebind, invalidation, snapshot, property/query ioctls, and the main inline accessors/macros used across the subsystem.

Important symbols/configuration: accessor helpers like `xe_vma_start()/size()/end()`, `xe_vma_bo()`, `xe_vma_is_userptr()/is_null()/is_cpu_addr_mirror()`, VM mode checks (`xe_vm_in_fault_mode()`, `xe_vm_in_lr_mode()`, `xe_vm_in_preempt_fence_mode()`), reservation helpers (`xe_vm_resv()`, `xe_vm_assert_held()`), and validation state helpers (`xe_vm_set_validating()`, `xe_vm_set_validation_exec()`).

Dependencies: mostly type declarations from `xe_vm_types.h`, `xe_bo_types.h`, DRM GPUVM types, and dma-resv/drm_exec abstractions.

Integration role: provides the common contract other Xe modules use to manipulate VM objects without reaching into layout details directly. The inline helpers encode important semantics, especially VMA classification and validation-state access.

Risks: many helpers are lock-sensitive and only advisory outside the documented lock regime. `xe_vma_end()` is effectively an exclusive end derived from `addr + range`, so callers must not treat it as inclusive. `xe_vm_has_valid_gpu_mapping()` is explicitly opportunistic and unsafe for strong correctness decisions without the stated locks.

Study notes: pair this header with `xe_vm_types.h`; the header tells you what the rest of the driver is allowed to assume about VM/VMA state and mode flags.
