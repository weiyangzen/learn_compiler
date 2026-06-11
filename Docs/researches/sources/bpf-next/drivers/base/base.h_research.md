# Research: sources/bpf-next/drivers/base/base.h

Source group: `group-001052-3aebeba01aa9`
Grouped report: `Docs/researches/groups/group-001052-3aebeba01aa9_research.md`

## `sources/bpf-next/drivers/base/base.h`
Purpose: internal header for `drivers/base/`, defining private core data structures and helper declarations not meant for external drivers. Important symbols include `struct subsys_private`, `struct driver_private`, `struct device_private`, many bus/device-driver helper prototypes, and small inline helpers like `device_set_driver()`.

Dependencies/integration: this is the glue header shared by driver-core implementation files such as `attribute_container.c` and `auxiliary.c`. Study notes: many fields here are lifecycle- and locking-sensitive; anything touching these structs outside `drivers/base/` would be violating the intended layering.
