# Research: sources/bpf-next/fs/xfs/xfs_sysctl.h

Source group: `group-003707-8ba63c9571e9`
Grouped report: `Docs/researches/groups/group-003707-8ba63c9571e9_research.md`

## `sources/bpf-next/fs/xfs/xfs_sysctl.h`
- Purpose: defines sysctl value containers, the `xfs_params` tunable set, legacy numeric enum identifiers, and the `xfs_globals` debug/runtime globals structure.
- Important symbols: `xfs_sysctl_val_t`, `xfs_param_t`, `struct xfs_globals`, and the config-guarded `xfs_sysctl_register()`/`xfs_sysctl_unregister()` declarations or stubs.
- Dependencies: tied to Linux sysctl support and to many fields consumed elsewhere such as `mount_delay`, `always_cow`, `bload_*_slack`, and timer knobs.
- Integration role: central declaration point for runtime knobs touched from sysctl handlers and sysfs debug attributes.
- Risks: the enum contains historical IDs and commented-out gaps; it reads like legacy compatibility scaffolding rather than a strongly maintained API surface.
- Study notes: `xfs_globals` mixes debug-only fields and always-built fields, so build configuration changes the structure layout and available knobs.
