# Research: sources/bpf-next/include/linux/transport_class.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/transport_class.h`
- Purpose: generic transport-class framework layered on the device model and attribute containers.
- Important symbols/configuration: `struct transport_class`, `struct anon_transport_class`, `struct transport_container`, declaration macros, and helpers to register/unregister devices and containers.
- Dependencies: device core, `attribute_container`, BUG helpers.
- Integration role: provides a reusable way for subsystems to attach transport-specific attributes and lifecycle hooks to devices.
- Risks: `transport_container_unregister()` BUGs if attribute-container unregistration reports failure, so misuse becomes fatal; macros instantiate global structs directly.
- Study notes: distinction is between named transport classes and anonymous match-based containers.
