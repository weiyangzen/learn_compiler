# Research: sources/bpf-next/drivers/gpu/drm/nova/driver.rs

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nova/driver.rs`
- Purpose: Nova’s auxiliary-bus DRM driver registration and ioctl table.
- Important symbols/deps: `NovaDriver`, `NovaDevice`, `NovaData`, `INFO`, auxiliary ID table for `NovaCore`/`nova-drm`, `drm::Driver` impl with `NOVA_GETPARAM`, `NOVA_GEM_CREATE`, `NOVA_GEM_INFO`.
- Integration/risk/study notes: probe creates a DRM device bound to an auxiliary device and registers it as foreign-owned. Functionality is intentionally minimal: driver object, file type, and GEM object type only.
