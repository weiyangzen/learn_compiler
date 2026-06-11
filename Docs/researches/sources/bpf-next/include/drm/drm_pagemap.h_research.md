# Research: sources/bpf-next/include/drm/drm_pagemap.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_pagemap.h`
Purpose: public DRM interface for device-private/ZONE_DEVICE memory, peer-to-peer mapping, and migration between system RAM and device memory. Important symbols: `drm_pagemap_addr`/`drm_pagemap_addr_encode()`, `drm_pagemap_ops`, `drm_pagemap`, `drm_pagemap_devmem_ops`, `drm_pagemap_devmem`, and `drm_pagemap_migrate_details`; most operational APIs are gated by `CONFIG_ZONE_DEVICE`, with NULL/no-op fallbacks otherwise. Dependencies: Linux HMM/memremap/device-page infrastructure, `dma_fence`, `kref`, `folio_zone_device_data()`. Integration role: this is the contract GPU drivers implement for mapping device pages, populating mm ranges, and migrating memory; risks are lifetime/power-management/device-removal races and correct interpretation of packed `proto/order/dir` metadata. Study notes: pair this header with implementation of migration/caching paths and any driver `copy_to_devmem`/`copy_to_ram` callbacks.
