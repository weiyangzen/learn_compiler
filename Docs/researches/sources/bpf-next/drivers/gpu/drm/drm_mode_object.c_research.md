# Research: sources/bpf-next/drivers/gpu/drm/drm_mode_object.c

Source group: `group-001634-21f1fe5a6014`
Grouped report: `Docs/researches/groups/group-001634-21f1fe5a6014_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_mode_object.c`
Purpose: Manages generic DRM mode object IDs, optional object refcounting, property attachment/value access, and object property get/set ioctls.

Important symbols/configuration:
- ID/object registration: `__drm_mode_object_add()`, `drm_mode_object_add()`, `drm_mode_object_register()`, `drm_mode_object_unregister()`.
- Lookup/refcounting: `__drm_mode_object_find()`, `drm_mode_object_find()`, `drm_mode_object_get()`, `drm_mode_object_put()`.
- Lease enforcement: `drm_mode_object_lease_required()` limits access to CRTC/connector/plane objects unless leased.
- Property wiring: `drm_object_attach_property()`, `drm_object_property_set_value()`, `drm_object_property_get_value()`, `drm_object_property_get_default_value()`, `drm_object_immutable_property_get_value()`.
- Userspace interfaces: `drm_mode_obj_get_properties_ioctl()` and `drm_mode_obj_set_property_ioctl()`.

Dependencies:
- `idr` protected by `dev->mode_config.idr_mutex`.
- DRM atomic property path (`drm_atomic_get_property`, `drm_atomic_set_property`, `drm_atomic_commit`) for atomic drivers.
- Legacy connector/CRTC/plane property setters for non-atomic drivers.
- DRM lease subsystem and modeset locking macros.

Integration role:
- Shared object/ID layer used by many KMS object types.
- Connects object-local property arrays to either legacy mutable software state or atomic state retrieval/commit paths.
- Central gate for userspace property enumeration and property updates.

Risks:
- Static vs refcounted objects are mixed in one API; `free_cb` presence changes lifetime semantics materially.
- Several warnings assume drivers do not expose/modify properties after registration; ordering bugs can leak userspace-visible inconsistent state.
- Property arrays are fixed-size (`DRM_OBJECT_MAX_PROPERTY`); overflow only warns and drops attachment.
- `set_property_atomic()` retries on `-EDEADLK`, but error paths rely on correct atomic-state cleanup discipline.

Study notes:
- The key split is between immutable/default values stored in `obj->properties->values[]` and mutable atomic values retrieved through atomic hooks.
- Lease checking happens at object lookup time, before property enumeration/set.
- `drm_mode_object_get_properties()` filters atomic-only and plane-color-pipeline properties based on file capabilities.
