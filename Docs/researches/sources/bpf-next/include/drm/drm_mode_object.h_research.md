# Research: sources/bpf-next/include/drm/drm_mode_object.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_mode_object.h`
- Purpose: base type and property container for user-visible DRM mode objects.
- Important symbols: `struct drm_mode_object`, `struct drm_object_properties`, and APIs for lookup/refcount/property access: `drm_mode_object_find/get/put`, `drm_object_property_set_value/get_value/get_default_value`, `drm_object_attach_property`, and `drm_mode_object_lease_required()`.
- Dependencies/integration: depends on `kref`, DRM leasing, and the property system. `DRM_OBJECT_MAX_PROPERTY` fixes the inline property/value array size at 64.
- Integration role: shared substrate for KMS objects such as framebuffers, connectors, and property blobs. It centralizes userspace ID, type tagging, property attachment, and optional dynamic-lifetime refcounting.
- Risks/study notes: the comments explicitly warn that atomic drivers should not use the mutable property value array for live state; mutable values belong in per-object atomic state. That split is a frequent source of confusion when reading DRM property code.
