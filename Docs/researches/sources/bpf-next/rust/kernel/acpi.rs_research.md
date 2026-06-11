# Research: sources/bpf-next/rust/kernel/acpi.rs

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/kernel/acpi.rs`
Purpose: Safe-ish Rust abstractions for ACPI device IDs and ACPI driver ID tables.

Important symbols/configuration: `IdTable<T>`, `DeviceId`, unsafe impls of `RawDeviceId` and `RawDeviceIdIndex`, `DeviceId::new`, `acpi_device_table!` macro. `ACPI_ID_LEN` is hardcoded to 16.

Dependencies/integration: Depends on low-level `bindings::acpi_device_id` plus generic `device_id` traits/macros from the Rust kernel crate. `build_assert!` enforces max ID size at compile time.

Risks: `DeviceId::new` assumes NUL-terminated `CStr` input and fixed ACPI field width. Raw trait impls are ABI-critical because they govern layout and driver-data offset interpretation.

Study notes: Good example of turning a raw binding struct into a typed wrapper plus module table metadata macro.
