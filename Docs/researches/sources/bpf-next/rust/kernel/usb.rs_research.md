# Research: sources/bpf-next/rust/kernel/usb.rs

Source group: `group-004168-38099af3c987`
Grouped report: `Docs/researches/groups/group-004168-38099af3c987_research.md`

## `sources/bpf-next/rust/kernel/usb.rs`
Purpose: Rust-side USB driver registration, device-id tables, and wrappers for `usb_interface`/`usb_device`. Important symbols: `Adapter<T: Driver>`, `Driver` trait, `DeviceId` constructors mirroring C USB ID macros, `IdTable`, `usb_device_table!`, `module_usb_driver!`, `Interface<Ctx>`, and internal `Device<Ctx>`; dependencies are driver/device frameworks, raw USB bindings, `Opaque`, `AlwaysRefCounted`, and `ThisModule`. Integration role: plugs Rust drivers into USB core by populating `usb_driver`, routing `probe`/`disconnect`, and storing driver-private data in the generic device layer. Risks/study notes: callback soundness depends on C core only invoking valid pointers and on successful `probe` having populated drvdata before `disconnect`; `DeviceId` indexing uses `driver_info` offset ABI, so table layout is part of the contract.
