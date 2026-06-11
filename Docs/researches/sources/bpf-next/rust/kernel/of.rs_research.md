# Research: sources/bpf-next/rust/kernel/of.rs

Source group: `group-004166-009ce0a5fc64`
Grouped report: `Docs/researches/groups/group-004166-009ce0a5fc64_research.md`

## `sources/bpf-next/rust/kernel/of.rs`
- Purpose: small Open Firmware / Device Tree adapter layer for matching devices from Rust platform drivers.
- Important symbols: `DeviceId(bindings::of_device_id)`, `IdTable<T>`, `DeviceId::new(&'static CStr)`, and `of_device_table!` which builds an `IdArray` plus `module_device_table!` aliasing for `modpost`.
- Dependencies/integration: integrates with generic `device_id::{RawDeviceId, RawDeviceIdIndex}` infrastructure; `index()` reads the `data` field so match tables can map kernel IDs back to Rust-side per-entry info.
- Risks: `DeviceId::new` manually zero-initializes and byte-copies the compatible string in const context; correctness depends on the provided `CStr` including NUL and fitting inside the underlying `compatible` buffer.
- Study notes: this file is intentionally minimal; most matching behavior is delegated to the shared device-id framework and platform-bus driver adapter logic elsewhere.
