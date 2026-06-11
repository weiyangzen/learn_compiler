# Research: sources/bpf-next/rust/kernel/auxiliary.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/auxiliary.rs`
Purpose: Rust binding layer for the Linux auxiliary bus, covering auxiliary driver registration, device IDs, device wrapper types, and auxiliary device registration lifetime.
Important symbols: `Adapter<T: Driver>` bridges the generic Rust `Driver` trait into C driver registration; `DeviceId` builds `modname.name` identifiers and supports `RawDeviceId`/index extraction; `Device<Ctx>` wraps `struct auxiliary_device`; `Registration` owns dynamic auxiliary-device add/remove.
Dependencies/integration: plugs into generic kernel driver infrastructure (`driver::DriverLayout`, `RegistrationOps`), device core abstractions, `Devres`, `ThisModule`, and C callbacks `__auxiliary_driver_register`, `auxiliary_device_init/add/delete/uninit`. `module_auxiliary_driver!` and `auxiliary_device_table!` are the Rust-facing declaration macros.
Risks/study notes: probe/remove correctness depends on `drvdata` being set exactly once and recovered with the expected type; `Registration::new` intentionally leaks the `KBox` after C init and relies on `Device::release` to reclaim memory. The root study target is ownership transfer between Rust-managed allocations and C-managed device lifetimes.
