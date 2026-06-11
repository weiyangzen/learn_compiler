# Research: sources/bpf-next/rust/kernel/net/phy.rs

Source group: `group-004165-c26eaf83af98`
Grouped report: `Docs/researches/groups/group-004165-c26eaf83af98_research.md`

## `sources/bpf-next/rust/kernel/net/phy.rs`
- Purpose: Rust PHYLIB abstraction for PHY devices and drivers, including device wrappers, register helpers, driver vtable generation, registration, IDs, and a `module_phy_driver!` macro.
- Important symbols: `Device` wraps `phy_device`; enums `DeviceState` and `DuplexMode` map selected PHY state; `Driver` is the user trait; `create_phy_driver<T>()` builds static `phy_driver`; `Registration` calls `phy_drivers_register/unregister`; `DeviceId` and `module_phy_driver!` tie driver registration to module device tables.
- Dependencies/integration: depends on `bindings`, `device::Device`, `device_id::RawDeviceId`, `reg` submodule, and module infrastructure; this is the Rust-side ABI glue for PHY drivers in the networking stack.
- Risks/study notes: many methods rely on caller context guarantees about `phy_device->lock` or equivalent C-side serialization rather than Rust types; unknown `phy_state` values collapse to `DeviceState::Error`; the generated module macro uses a `static mut DRIVERS` array pinned in place for C registration.
