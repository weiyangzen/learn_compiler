# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_drm_client.c

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_drm_client.c`
Purpose: allocates/frees per-open DRM client objects and, under `CONFIG_PROC_FS`, reports fdinfo memory/run-time stats plus tracks internal BO ownership for those stats. Important symbols: `xe_drm_client_alloc()`, `__xe_drm_client_free()`, `xe_drm_client_add_bo/remove_bo()`, `show_meminfo()`, `show_run_ticks()`, `xe_drm_client_fdinfo()`. Dependencies/integration: walks `drm_file` object IDRs, Xe client BO lists, exec queues, GT topology, forcewake, PM runtime, and hardware timestamps to implement the DRM fdinfo usage-stats contract. Risks/study notes: stats gathering mixes trylock and slowpath locking to avoid deadlocks; run-tick reporting is skipped entirely for SR-IOV VFs because timestamp registers are inaccessible; `pending_removal` synchronization ensures closing queues update their run ticks before fdinfo reads.
