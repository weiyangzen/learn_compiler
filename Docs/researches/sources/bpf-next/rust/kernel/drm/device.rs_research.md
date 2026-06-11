# Research: sources/bpf-next/rust/kernel/drm/device.rs

Source group: `group-004163-ecaca76c4d3c`
Grouped report: `Docs/researches/groups/group-004163-ecaca76c4d3c_research.md`

## `sources/bpf-next/rust/kernel/drm/device.rs`
- Purpose: typed Rust wrapper for `struct drm_device` paired with a specific `drm::Driver` implementation and inline driver data.
- Important symbols/config: `Device<T>` stores `Opaque<drm_device>` plus `T::Data`; static `VTABLE` builds a `drm_driver` from driver metadata, GEM object ops, file callbacks, and ioctl tables; `new` allocates with `__drm_dev_alloc`, initializes `data`, then swaps in the final vtable with `release`.
- Dependencies: `device`, `drm::driver::AllocImpl`, `drm::File`, `ARef`, workqueue traits, `Kmalloc` layout helpers, raw DRM bindings.
- Integration role: core typed device object underpinning DRM driver registration, file opens, GEM allocation callbacks, and workqueue integration.
- Risks/study notes: init sequence deliberately uses a temporary vtable without `release` until `data` is initialized to avoid dropping uninitialized Rust fields on failure; `from_raw` is only sound when the C `drm_device` is embedded in the expected `Device<T>` type.
