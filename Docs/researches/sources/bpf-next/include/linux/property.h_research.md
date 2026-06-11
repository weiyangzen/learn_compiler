# Research: sources/bpf-next/include/linux/property.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/property.h`
Purpose: large unified firmware/software property API spanning device properties, fwnodes, graph traversal, software nodes, and inline property entry construction. Important pieces include `device_property_*` / `fwnode_property_*`, child/parent iteration macros, reference parsing, `struct property_entry`, `SOFTWARE_NODE_REFERENCE`, `PROPERTY_ENTRY_*` initializers, graph helpers, software-node registration APIs, and endian/compatibility helpers. Integration is broad across DT/ACPI/software-node consumers; risks are reference-lifetime management (`fwnode_handle_put` / scoped macros), compile-time initializer subtleties, and property typing/length correctness in the property-entry macros.
