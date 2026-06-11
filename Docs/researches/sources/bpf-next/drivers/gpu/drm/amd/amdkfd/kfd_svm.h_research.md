# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_svm.h

Source group: `group-001373-00f96d5ec406`
Grouped report: `Docs/researches/groups/group-001373-00f96d5ec406_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_svm.h`
Purpose: internal SVM data model and API surface, with full implementation exposed only under `CONFIG_HSA_AMD_SVM`.

Important symbols/configuration:
- `SVM_RANGE_VRAM_DOMAIN` tags VRAM-backed DMA addresses; `SVM_ADEV_PGMAP_OWNER` chooses HMM owner identity.
- `struct svm_range_bo` models shared VRAM BO backing plus eviction fence/work/refcount.
- `enum svm_work_list_ops` and `struct svm_work_list_item` define deferred range mutations.
- `struct svm_range` is the core tracked object: interval-tree membership, DMA mappings per GPU, BO backing, attributes, notifier, deferred/child lists, accessibility bitmaps, mapping state, queue refcount.
- Inline `svm_range_lock/unlock` pair with `memalloc_noreclaim_save/restore`, so range locking also suppresses reclaim recursion.
- Declares SVM init/fini, ioctl, retry-fault restore, deferred work, CRIU, VRAM, DMA unmap, XNACK switching, and utility lookups.
- Fallback `#else` stubs return neutral errors or no-ops when SVM is disabled.

Dependencies:
- Pulls in Linux locking/MM headers plus `amdgpu.h` and `kfd_priv.h`.
- Public macro `KFD_IS_SVM_API_SUPPORTED` depends on `adev->kfd.pgmap.type` or `apu_prefer_gtt`.

Integration role:
- Shared contract between KFD SVM implementation and the rest of amdkfd/topology/AMDGPU code.
- Also gates feature exposure: callers can compile against stubs when SVM support is off.

Risks:
- `svm_range_lock` doing memory-allocation mode switching is easy to miss during maintenance.
- The header comment documents many invariants, but some field names in comments are misspelled/outdated (`perferred`, `perfetch`), suggesting drift risk.

Study notes:
- The `struct svm_range` comment is the best compact map of the subsystem state machine.
- Compare the real declarations here against the fallback stubs to understand what higher layers expect when SVM is absent.
