# Research: sources/bpf-next/rust/kernel/driver.rs

Source group: `group-004163-ecaca76c4d3c`
Grouped report: `Docs/researches/groups/group-004163-ecaca76c4d3c_research.md`

## `sources/bpf-next/rust/kernel/driver.rs`
- Purpose: generic driver-registration and device/driver matching framework for bus abstractions.
- Important symbols/config: unsafe `DriverLayout` describes how a bus-specific driver struct embeds `struct device_driver`; unsafe `RegistrationOps` supplies subsystem-specific register/unregister calls; `Registration<T>` attaches a generic `post_unbind_rust` callback that drops stored driver private data after unbind; `Adapter` provides shared OF/ACPI ID-table matching logic.
- Dependencies: `device`, `acpi`, `of`, `Opaque`, `ThisModule`, raw driver-core bindings via `bindings::device_driver`.
- Integration role: reusable layer for building PCI/platform/auxiliary-style Rust bus frameworks and their `module_driver!` helpers.
- Risks/study notes: `callbacks_attach` mutates an embedded C subobject at a byte offset supplied by unsafe trait implementers, so offset mistakes corrupt driver state; the generic `post_unbind_callback` assumes `T::DriverData` matches what the bus stored in device drvdata.
