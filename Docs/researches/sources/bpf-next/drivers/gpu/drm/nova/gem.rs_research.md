# Research: sources/bpf-next/drivers/gpu/drm/nova/gem.rs

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nova/gem.rs`
- Purpose: Nova GEM driver object definition and thin helpers around kernel DRM GEM APIs.
- Important symbols/deps: empty `NovaObject` driver data, `NovaObject::new()`, `lookup_handle()`, `gem::DriverObject` impl.
- Integration/risk/study notes: size `0` is rejected and all allocations are page-aligned before calling `gem::Object::new()`. No backing-storage policy is shown in this subset, so this is currently metadata-only driver state.
