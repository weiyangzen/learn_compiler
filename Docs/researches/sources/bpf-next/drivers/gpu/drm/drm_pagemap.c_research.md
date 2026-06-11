# Research: sources/bpf-next/drivers/gpu/drm/drm_pagemap.c

Source group: `group-001635-e8169a3f28e8`
Grouped report: `Docs/researches/groups/group-001635-e8169a3f28e8_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_pagemap.c`
- Purpose: core DRM pagemap implementation for migrating anonymous `mm_struct` ranges between system RAM and device-private memory, plus eviction back to RAM and page-fault recovery for device pages.
- Important symbols: `struct drm_pagemap_zdd` stores per-zone-device page metadata and owns deferred `drm_pagemap_devmem` release; `drm_pagemap_migrate_to_devmem()` is the main RAM->device migration entry; `drm_pagemap_evict_to_ram()` and `__drm_pagemap_migrate_to_ram()` handle device->RAM paths; `drm_pagemap_pagemap_ops_get()` exposes `dev_pagemap_ops` callbacks (`folio_free`, `migrate_to_ram`, `folio_split`).
- Dependencies/configuration: tightly coupled to Linux HMM/migration APIs (`migrate_vma_*`, `migrate_device_*`, `MIGRATE_PFN_*`), DMA mapping, folios, `dev_pagemap`, DMA fences, and DRM driver callbacks in `drm_pagemap_ops` / `drm_pagemap_devmem_ops`.
- Integration role: this is the runtime bridge between DRM SVM-style users of device memory and generic kernel migration/page-fault infrastructure; drivers provide allocation/copy/map/unmap hooks while core code sequences migration, refcounting, page tagging, and fallback-to-RAM behavior.
- Risks: migration logic is order/folio-sensitive and handles compound pages manually; partial migration races turn into `-EBUSY`; same-pagemap fragmentation behavior is policy-driven via `mdetails`; error paths must unlock/put migrated folios precisely; `drm_pagemap_page_to_dpagemap()` is explicitly unsafe for non-pagemap pages.
- Study notes: pay attention to the `migrate_range_loc` batching heuristic, `timeslice_expiration` throttling of fault-driven bounce-back, and the deferred device/module put path via global workqueue in `drm_pagemap_release()`.
