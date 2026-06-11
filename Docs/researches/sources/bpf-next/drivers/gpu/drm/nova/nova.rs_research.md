# Research: sources/bpf-next/drivers/gpu/drm/nova/nova.rs

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nova/nova.rs`
- Purpose: Rust module entry point for Nova.
- Important symbols/deps: declares `driver`, `file`, `gem` modules and registers `NovaDriver` via `kernel::module_auxiliary_driver!`.
- Integration/risk/study notes: module metadata uses name `"Nova"` while DRM info uses lowercase `"nova"`; harmless but worth noting when tracing logs/module names.
