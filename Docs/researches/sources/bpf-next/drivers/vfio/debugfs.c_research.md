# Research: sources/bpf-next/drivers/vfio/debugfs.c

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/debugfs.c`
- Purpose: exposes VFIO migration state/features in debugfs when enabled.
- Important symbols/config: root `debug/vfio`; per-device `migration/state` and `migration/features`; helpers `vfio_device_debugfs_init/exit()`.
- Dependencies/integration: only meaningful for devices with `vdev->mig_ops`; reads migration state via `migration_get_state()` and flags via `migration_flags`/`log_ops`.
- Risks: debugfs is diagnostic-only, but assumes migration ops are valid; unsupported states are printed as `Invalid`.
- Study notes: small but useful for confirming migration capability wiring without userspace ioctls.
