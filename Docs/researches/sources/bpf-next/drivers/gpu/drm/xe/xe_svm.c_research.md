# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_svm.c

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_svm.c`
- Purpose: Main Shared Virtual Memory implementation: GPU-SVM notifier integration, range lifecycle, page-fault handling, VRAM migration, pagemap management, and TLB invalidation coordination.
- Important symbols/config: `xe_svm_init()/close()/fini()/flush()`, notifier path `xe_svm_invalidate()`, garbage collector, `xe_svm_handle_pagefault()`, range helpers, DGFX pagemap support behind `CONFIG_DRM_XE_PAGEMAP`, `xe_svm_copy()` 8MB chunk migration path, and pagemap cache/shrinker/device-memory open helpers.
- Dependencies/integration/risk/study: Heavy integration with `drm_gpusvm`, `drm_pagemap`, VM/VMA/BO/page-reclaim/migrate/TLB-inval subsystems, GT stats, PM runtime, and per-tile VRAM. Risks are high: multiple lock domains, notifier-time constraints, retry-driven pagefault flow, partial VRAM allocation fallback, and async pagemap destruction/caching; study order should be `xe_svm_handle_pagefault()` -> range page collection -> `xe_vm_range_rebind()` -> invalidation/GC.
