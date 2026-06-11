# Research: sources/bpf-next/drivers/gpu/drm/drm_auth.c

Source group: `group-001626-c2b56f86c436`
Grouped report: `Docs/researches/groups/group-001626-c2b56f86c436_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_auth.c`
- Purpose: DRM master/authentication management for primary nodes, including magic-token authentication, master acquisition/drop, and master object lifetime.
- Important symbols: `drm_is_current_master()`, `drm_getmagic()`, `drm_authmagic()`, `drm_master_create()`, `drm_setmaster_ioctl()`, `drm_dropmaster_ioctl()`, `drm_master_open()`, `drm_master_release()`, `drm_master_get/put()`, and internal permission helpers `drm_master_check_perm`, `drm_new_set_master`, `drm_set_master`, `drm_drop_master`.
- Core behavior: each file gets associated with a `drm_master`; exactly one master is current on the device. `GETMAGIC` allocates a per-master magic in `magic_map`; `AUTHMAGIC` marks the target file authenticated and clears the mapping entry. Opening a primary node can implicitly create/become master if none exists.
- Permission model: modern relaxed rule is “was master in this process” or `CAP_SYS_ADMIN`; this preserves rootless/logind-style workflows while preventing arbitrary master stealing/dropping. Lease lessees are explicitly forbidden from becoming or dropping real master.
- Dependencies/integration: uses `master_mutex`, per-file `master_lookup_lock`, IDR maps, krefs, device driver `master_set/master_drop` hooks, and lease infrastructure (`drm_lease_owner`, `drm_lease_revoke`, `drm_lease_destroy`).
- Risks/study notes: state is split across `dev->master`, `file_priv->master`, `is_master`, `was_master`, and `authenticated`; lock discipline matters because current-master checks rely on either the spinlock or master mutex. Release path revokes leases only for real masters and drops magic-map entries. Good study point: this file is authorization/control-plane logic, separate from render/atomic data-plane code.
