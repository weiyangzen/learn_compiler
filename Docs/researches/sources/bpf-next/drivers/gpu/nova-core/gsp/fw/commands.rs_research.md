# Research: sources/bpf-next/drivers/gpu/nova-core/gsp/fw/commands.rs

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/gsp/fw/commands.rs`
Hand-written wrappers around generated GSP firmware payload structs. `GspSetSystemInfo::init` fills `bindings::GspSystemInfo` from PCI BARs/IDs plus hard-coded VA and PCI-mirror values, while `PackedRegistryEntry`, `PackedRegistryTable`, and `GspStaticConfigInfo` expose the small command/message payloads the rest of the driver uses.

Dependencies are the Rust kernel PCI/device/init/transmute APIs plus `super::bindings`; integration-wise this is the typed boundary between Nova code and the firmware ABI. Main risks are the hard-coded constants, only supporting DWORD registry entries, and the explicit unsafe `AsBytes`/`FromBytes` impls that knowingly ignore padding rules because these objects stay kernel-internal.
