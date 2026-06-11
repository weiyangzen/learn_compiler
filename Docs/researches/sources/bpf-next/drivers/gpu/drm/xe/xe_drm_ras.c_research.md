# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_drm_ras.c

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_drm_ras.c`
Purpose: initializes per-device DRM RAS error-counter nodes, one per severity class, backed by Xe-owned atomic counters. Important symbols: `hw_query_error_counter()`, severity-specific query callbacks, `allocate_and_copy_counters()`, `assign_node_params()`, `register_nodes()`, `xe_drm_ras_init()`. Dependencies/integration: depends on `drm_ras_node_register/unregister`, PCI BDF formatting for `device_name`, `xe->ras` storage, and `drmm_add_action_or_reset()` for teardown. Risks/study notes: node registration is all-or-nothing per severity loop; device name strings and counter arrays are dynamically allocated and manually cleaned up; current counters are software-owned atomics only, so hardware population happens elsewhere.
