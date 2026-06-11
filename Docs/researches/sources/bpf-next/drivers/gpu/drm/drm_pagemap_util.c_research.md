# Research: sources/bpf-next/drivers/gpu/drm/drm_pagemap_util.c

Source group: `group-001635-e8169a3f28e8`
Grouped report: `Docs/researches/groups/group-001635-e8169a3f28e8_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_pagemap_util.c`
- Purpose: support utilities around pagemap caching, shrinker-based reclamation of inactive pagemaps, and “owner” grouping for fast-interconnect peer devices.
- Important symbols: `struct drm_pagemap_cache` tracks one cached `drm_pagemap`; `drm_pagemap_get_from_cache()` revives active/inactive cached pagemaps; `drm_pagemap_shrinker_add()` / `drm_pagemap_shrinker_scan()` hand inactive pagemaps to VM shrinker reclaim; `drm_pagemap_acquire_owner()` / `drm_pagemap_release_owner()` manage shared interconnect-group ownership.
- Dependencies/configuration: uses DRM managed cleanup (`devm_add_action_or_reset`), Linux shrinker API, completions, `drm_dev_enter()/exit()` liveness checks, and list/spinlock/mutex coordination.
- Integration role: lets drivers reuse destroyed pagemaps instead of reallocating them, and lets pagemap peers that share a fast interconnect advertise a common owner token for higher-level policy decisions.
- Risks: cache revival has subtle races with shrinker reclaim, mitigated by `queued` completion plus `drm_pagemap_shrinker_cancel()`; `drm_pagemap_cache_set_pagemap()` assumes caller serialized lookup/create/set; owner grouping depends entirely on caller-supplied `has_interconnect()` symmetry and consistency.
- Study notes: cache semantics distinguish active `refcount > 0` from inactive `refcount == 0 but cached`; shrinker teardown assumes device-managed destruction drains inactive entries cleanly.
