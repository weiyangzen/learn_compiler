# Research: sources/bpf-next/include/linux/fwnode.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/fwnode.h`
Purpose: low-level generic firmware-node abstraction shared across OF/ACPI/software nodes, including property access, graph endpoints, and fw_devlink relationships. Key symbols/configuration: `struct fwnode_handle`, `fwnode_operations`, `fwnode_link`, endpoint/reference structs, flag bits like `FWNODE_FLAG_LINKS_ADDED`, and helper macros `fwnode_call_*`. Dependencies/integration: central glue between firmware representations and device core, graph APIs, DMA capability queries, IRQ/iomap lookups, and supplier/consumer link management. Risks/study notes: ops are intentionally sparse and error semantics differ between bool/int/ptr helpers; supplier-consumer link flags and initialization state affect probe ordering, so this header is important for device-dependency reasoning.
