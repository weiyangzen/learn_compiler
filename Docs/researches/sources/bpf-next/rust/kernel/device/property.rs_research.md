# Research: sources/bpf-next/rust/kernel/device/property.rs

Source group: `group-004163-ecaca76c4d3c`
Grouped report: `Docs/researches/groups/group-004163-ecaca76c4d3c_research.md`

## `sources/bpf-next/rust/kernel/device/property.rs`
- Purpose: Rust interface to firmware node (`fwnode_handle`) queries, including scalar properties, integer arrays, child traversal, and reference-argument lookup.
- Important symbols/config: `FwNode` is a refcounted wrapper with `AlwaysRefCounted`; `Property` and `PropertyInt` make `property_read` generic over `CString`, integers, and fixed-size arrays; `PropertyGuard` distinguishes required vs optional properties and logs missing required ones with `dev_err!`.
- Dependencies: firmware/property bindings (`fwnode_property_*`, child-node iteration helpers), `ARef`, `CString`, `KVec`, `Device`, `MaybeUninit`.
- Integration role: user-facing property layer returned from `Device::fwnode()`, intended for drivers and subsystems consuming OF/ACPI/unified property data.
- Risks/study notes: array reads assume C helpers fully initialize the requested output slice on success; `property_read_array_vec` trusts caller-provided `len`; `children()` carefully transfers refcounts with `ARef::into_raw` to match `fwnode_get_next_child_node` semantics.
