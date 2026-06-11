# Research: sources/bpf-next/drivers/gpu/drm/drm_lease.c

Source group: `group-001633-68509cc446c3`
Grouped report: `Docs/researches/groups/group-001633-68509cc446c3_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_lease.c`
- **Purpose:** Implements DRM display-resource leasing, allowing a DRM master to grant a subset of KMS objects to another master via a separate file descriptor.
- **Important symbols:** Ownership helpers `drm_lease_owner()`, `_drm_lease_held_master()`, `drm_lease_held()`, `drm_lease_filter_crtcs()`, lifecycle functions `drm_lease_create()`, `drm_lease_destroy()`, `drm_lease_revoke()`, validation helpers `validate_lease()` and `fill_object_idr()`, and user entry points `drm_mode_create_lease_ioctl()`, `drm_mode_list_lessees_ioctl()`, `drm_mode_get_lease_ioctl()`, `drm_mode_revoke_lease_ioctl()`.
- **Dependencies/configuration:** Uses `drm_master`, `mode_config.object_idr`, `mode_config.idr_mutex`, object lookup via `drm_mode_object_find()`, file cloning via `file_clone_open()`, and sysfs notifications via `drm_sysfs_lease_event()`. Leasing requires `DRIVER_MODESET`.
- **Integration role:** It layers policy on top of normal DRM master/file handling: lessors own or already control the objects, lessees get a new `drm_master` plus cloned file, and later KMS object enumeration/filtering checks lease ownership before exposing or mutating resources.
- **Risks:** Subleases are explicitly forbidden; callers trying to lease from a lessee get `-EINVAL`. Lease validity is stricter than “any objects”: it requires at least one CRTC and connector, and a plane too when universal planes are enabled. Revocation empties lease IDRs without destroying the lessee object immediately, so code must treat “exists” and “currently holds objects” differently.
- **Study notes:** When universal planes are disabled, leasing a CRTC implicitly adds its primary and cursor planes. The IDR stored in `master->leases` is used as a set, not an object pointer map; the global mode object IDR remains the source of actual objects.
