# Research: sources/bpf-next/drivers/gpu/drm/tyr/tyr.rs

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/tyr/tyr.rs`
- Purpose: Rust crate entry/module declaration for Tyr.
- Key symbols: module declarations and `kernel::module_platform_driver!`.
- Integration role: binds platform-driver type `TyrPlatformDriverData` to module metadata.
- Study note: very thin entry point; all behavior lives in submodules.
