# Research: sources/bpf-next/rust/kernel/drm/driver.rs

Source group: `group-004163-ecaca76c4d3c`
Grouped report: `Docs/researches/groups/group-004163-ecaca76c4d3c_research.md`

## `sources/bpf-next/rust/kernel/drm/driver.rs`
- Purpose: DRM-specific driver trait and userspace registration wrapper.
- Important symbols/config: `Driver` trait binds associated `Data`, GEM `Object`, `File`, metadata, and static ioctl table; `AllocOps` describes memory-manager callbacks used by `drm::device::Device`; `Registration<T>` calls `drm_dev_register` and unregisters on drop; `new_foreign_owned` ties registration lifetime to a bound generic `Device` through devres.
- Dependencies: `drm`, generic `device`, `devres`, `ARef`, DRM bindings.
- Integration role: bridge from typed Rust DRM devices to the DRM core’s registration lifecycle, including optional device-managed auto-unregister.
- Risks/study notes: `new_foreign_owned` checks that the DRM device’s underlying generic device matches the provided bound device by raw pointer equality; safe lifetime behavior relies on devres unregister ordering rather than local state in `Registration<T>`.
