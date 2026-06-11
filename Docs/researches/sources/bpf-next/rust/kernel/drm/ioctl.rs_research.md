# Research: sources/bpf-next/rust/kernel/drm/ioctl.rs

Source group: `group-004163-ecaca76c4d3c`
Grouped report: `Docs/researches/groups/group-004163-ecaca76c4d3c_research.md`

## `sources/bpf-next/rust/kernel/drm/ioctl.rs`
- Purpose: ioctl-number helpers and macro machinery for declaring typed DRM ioctl tables.
- Important symbols/config: `IO`, `IOR`, `IOW`, `IOWR` wrap generic ioctl encoders with `DRM_IOCTL_BASE`; flag constants expose DRM ioctl permission bits; `declare_drm_ioctls!` builds a static `drm_ioctl_desc` array and generates per-ioctl C callbacks.
- Dependencies: generic `ioctl` module, `uapi`, `bindings::drm_ioctl_desc`, `drm::Device`, `drm::File`.
- Integration role: compile-time-checked bridge from Rust ioctl handlers to DRM core dispatch, referenced by `drm::Driver::IOCTLS`.
- Risks/study notes: macro asserts command ordering and struct size equality with UAPI ioctl encoding, but explicitly notes there is no type-system enforcement that the runtime device/file belong to the same driver for a generated handler.
