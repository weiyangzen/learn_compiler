# Research: sources/bpf-next/include/drm/drm_auth.h

Source group: `group-003716-667ffd2f65d2`
Grouped report: `Docs/researches/groups/group-003716-667ffd2f65d2_research.md`

## `sources/bpf-next/include/drm/drm_auth.h`
- Purpose: internal DRM authentication/mastering definitions, including legacy magic-token auth and DRM leasing relationships.
- Important symbols: `struct drm_master` with `refcount`, `unique` busid string, `magic_map`, `driver_priv`, leasing fields (`lessor`, `lessee_id`, `lessees`, `leases`, `lessee_idr`), plus helpers `drm_master_get()`, `drm_file_get_master()`, `drm_master_put()`, `drm_is_current_master()`, `drm_master_create()`.
- Dependencies: `linux/idr.h`, `linux/kref.h`, `linux/wait.h`, `struct drm_file`, and `struct drm_device`.
- Integration role: central authority object for primary-node access control and KMS resource leasing. Other DRM subsystems consult the current master to decide whether a file may manipulate leased objects.
- Risks: lifetime and lock domains matter. Comments tie fields to either `master_mutex` or `mode_config.idr_mutex`; violating those rules can corrupt auth token tables or lease topology. Lessor/lessee references also imply nontrivial destruction ordering.
- Study notes: the header reveals that “master” now covers both old auth tokens and modern display leasing. For study, separate those concerns mentally: `magic_map` is legacy auth, `leases`/`lessees` are lease management.
