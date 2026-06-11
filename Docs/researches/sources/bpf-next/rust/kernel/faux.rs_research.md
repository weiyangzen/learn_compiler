# Research: sources/bpf-next/rust/kernel/faux.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/faux.rs`
- Purpose: RAII wrapper for registering/unregistering kernel faux-bus devices.
- Important symbols: `Registration(NonNull<faux_device>)`, `Registration::new`, `AsRef<device::Device>`, `Drop`.
- Dependencies/integration: thin layer over `bindings::faux_device_create/destroy`; integrates with the generic `device::Device` abstraction so faux devices can be treated as normal devices.
- Risks/study notes: construction assumes C API returns either valid pointer or `NULL`; thread-safety is asserted manually with `unsafe impl Send/Sync`, so the correctness depends on device-core guarantees and single-destroy ownership.
