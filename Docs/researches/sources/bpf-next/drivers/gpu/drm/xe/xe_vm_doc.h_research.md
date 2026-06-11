# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_vm_doc.h

Source group: `group-001845-2ee48e6680d9`
Grouped report: `Docs/researches/groups/group-001845-2ee48e6680d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vm_doc.h`
Purpose: in-tree design documentation for Xe VM behavior. It explains intended semantics for VM creation, bind/unbind, userptr, compute mode, fault mode, locking, and dma-resv slot usage.

Important symbols/configuration: documents user-visible flags and operations such as `DRM_XE_VM_CREATE_FLAG_*`, `DRM_XE_VM_BIND_OP_*`, `DRM_XE_VM_BIND_FLAG_IMMEDIATE`, scratch-page mode, fault mode, and preempt fences.

Dependencies: narrative only, but it maps directly onto the implementation in `xe_vm.c` and related SVM/PT/exec modules.

Integration role: this is the architecture reference for why the implementation uses hybrid CPU/GPU PT updates, preempt fences, deferred binds in fault mode, and the specific lock/resv ordering model.

Risks: documentation can drift from code, especially around newer madvise/purgeable logic or recent fault-mode behavior. Use it as intent, then verify details in `xe_vm.c`.

Study notes: the most useful sections for code reading are “Munmap semantics for unbinds”, “Compute mode”, “Fault mode”, “Locking”, and “dma-resv usage”; they explain most of the non-obvious control flow in the implementation.
