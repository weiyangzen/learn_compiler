# Research: sources/bpf-next/include/drm/drm_gpusvm.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_gpusvm.h`
- Purpose: public DRM header for GPU shared virtual memory tracking. It models a per-`mm_struct` SVM space (`struct drm_gpusvm`), MMU interval notifiers (`struct drm_gpusvm_notifier`), tracked address subranges (`struct drm_gpusvm_range`), and page-state metadata (`struct drm_gpusvm_pages`).
- Important symbols: `struct drm_gpusvm_ops` is the driver extension point; only `invalidate()` is mandatory, while notifier/range alloc/free hooks are optional. Core lifecycle and range APIs are declared via `drm_gpusvm_init/fini/free`, `drm_gpusvm_range_find_or_insert/remove/evict/get_pages/unmap_pages`, plus lower-level page helpers like `drm_gpusvm_get_pages()` and `drm_gpusvm_scan_mm()`.
- Dependencies/configuration: depends on Linux MM internals (`mmu_notifier.h`, interval trees, `kref`) and DRM page-map abstractions (`drm_pagemap`, `dev_pagemap`). `CONFIG_LOCKDEP` adds `lock_dep_map` plus `drm_gpusvm_driver_set_lock()` annotation support.
- Integration role: sits beside `drm_gpuvm` but targets CPU/GPU shared VA invalidation and page migration state. The inline iterator macros expose notifier/range trees as list walks, making this header central to fault handling and invalidation paths in drivers implementing SVM.
- Risks/study notes: locking is critical. Comments explicitly distinguish data that must be updated under `notifier_lock`; iterator macros are only safe under the driver SVM lock or notifier lock, with `_safe` variants required for removal. The page flags encode subtle state combinations (`partial_unmap`, `has_devmem_pages`, `allow_mixed`) that likely drive migration correctness.
