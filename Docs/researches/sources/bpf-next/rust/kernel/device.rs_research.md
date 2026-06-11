# Research: sources/bpf-next/rust/kernel/device.rs

Source group: `group-004163-ecaca76c4d3c`
Grouped report: `Docs/researches/groups/group-004163-ecaca76c4d3c_research.md`

## `sources/bpf-next/rust/kernel/device.rs`
- Purpose: core Rust abstraction for `struct device`, including context-typed references (`Normal`, `Bound`, `Core`, `CoreInternal`), refcounting, logging, firmware-node access, and bound-driver private data handling.
- Important symbols/config: `Device<Ctx>` is `repr(transparent)` over `bindings::device`; `CoreInternal::set_drvdata` stores pinned `KBox<T>` as foreign data and writes a `TypeId` into `device_private.driver_type`; `Bound::drvdata` validates type identity before borrowing; macros `impl_device_context_deref!` and `impl_device_context_into_aref!` encode the context hierarchy.
- Dependencies: `ARef`, `ForeignOwnable`, `Opaque`, `TypeId`, many raw device-core bindings (`get_device`, `put_device`, `dev_set_drvdata`, `_dev_printk`, `__dev_fwnode`, `dev_name`).
- Integration role: shared device foundation used by bus abstractions, devres, DMA, DRM, property APIs, and driver registration code.
- Risks/study notes: `from_raw` is broadly unsafe and caller-chosen `Ctx` must match the actual lifetime guarantees of the scope; private-data typing depends on raw `TypeId` storage layout inside C memory and a static size assertion; `pr_dbg` is gated by `debug_assertions`, not dynamic debug.
