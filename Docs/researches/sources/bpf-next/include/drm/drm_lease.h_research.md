# Research: sources/bpf-next/include/drm/drm_lease.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_lease.h`
- Purpose: leasing interface for DRM masters and mode objects. It exposes ownership queries, lease checks, revoke/destroy helpers, and lease-related ioctls.
- Important symbols: `drm_lease_owner()`, `drm_lease_destroy()`, `drm_lease_held()`, `_drm_lease_held()`, `drm_lease_revoke()`, and the four mode ioctls for create/list/get/revoke lease.
- Dependencies/integration: forward-declares `drm_master`, `drm_file`, `drm_device`; integrates with mode-object permission checks elsewhere in DRM.
- Integration role: this is the narrow public surface for DRM object leasing, letting KMS resources be delegated to sub-clients while preserving master ownership structure.
- Risks/study notes: `_drm_lease_held()` suggests an internal/raw check distinct from the public wrapper. The actual policy is not visible here, so consumers should treat lease checks as part of object lookup/authorization, not a standalone convenience.
