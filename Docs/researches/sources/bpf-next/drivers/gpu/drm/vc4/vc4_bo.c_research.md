# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_bo.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_bo.c`
- Purpose: VC4 GEM/BO implementation for contiguous DMA-backed memory, including BO creation, caching, purgeable userspace BO support, labeling/stats, mmap/export behavior, and related ioctls.
- Important symbols: label machinery `bo_type_names`, `vc4_get_user_label`, `vc4_bo_set_label`; cache/purge functions `vc4_bo_cache_purge`, `vc4_bo_get_from_cache`, `vc4_bo_userspace_cache_purge`, `vc4_free_object`; allocation APIs `vc4_create_object`, `vc4_bo_create`, `vc4_bo_dumb_create`; usecount/madv APIs `vc4_bo_inc_usecnt`, `vc4_bo_dec_usecnt`; ioctls `vc4_create_bo_ioctl`, `vc4_mmap_bo_ioctl`, `vc4_create_shader_bo_ioctl`, `vc4_set_tiling_ioctl`, `vc4_get_tiling_ioctl`, `vc4_label_bo_ioctl`; init `vc4_bo_cache_init`.
- Dependencies/configuration: built for `vc4->gen <= VC4_GEN_4` only in this file; relies on GEM DMA helpers, VMA APIs, DMA-BUF export, shader validation, debugfs, timers/workqueues, and VC4-specific BO fields like `validated_shader`, `madv`, `usecnt`, `t_format`.
- Integration role: central memory-management layer for V3D/scanout BOs on VC4, exposing user ABI for BO create/mmap/label/tiling and providing caching to hide expensive contiguous DMA allocation.
- Risks: cache/purge state machine is subtle, combining object refcount, separate `usecnt`, `madv` state, and purgeable-list membership; shader BOs have extra validation and mmap/export restrictions; generation guards imply this code is not reusable for VC5+ without adjacent support.
- Study notes: freeing prefers kernel BO cache, then falls back to real destruction; DMA pressure first purges kernel cache, then userspace purgeable cache; purged BOs fault with `SIGBUS`; exported BOs are effectively made unpurgeable because export holds content-live semantics.
