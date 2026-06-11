# Research: sources/bpf-next/drivers/gpu/drm/drm_property.c

Source group: `group-001636-8f58b2d95908`
Grouped report: `Docs/researches/groups/group-001636-8f58b2d95908_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_property.c`
- Purpose: DRM property object and blob implementation, including property creation helpers, value validation, and userspace get/create/destroy blob ioctls.
- Important symbols: `drm_property_create_*()` family for enum/bitmask/range/object/bool; `drm_property_add_enum()` and `drm_property_destroy()`; blob lifecycle `drm_property_create_blob()`, `drm_property_blob_get/put/lookup`, `drm_property_replace_*`; validation helpers `drm_property_change_valid_get/put()`.
- Dependencies/integration/risks: integrates with mode objects, per-device property/blob lists, userspace copy helpers, and atomic property storage on DRM objects. Study how property flags define legal value spaces and how blob/object properties return referenced objects to close lifetime races. Risk areas are strict flag/name validation, blob ownership across file-private lists, and callers needing external locking when swapping blob pointers.
