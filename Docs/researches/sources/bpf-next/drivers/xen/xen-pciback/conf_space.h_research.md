# Research: sources/bpf-next/drivers/xen/xen-pciback/conf_space.h

Source group: `group-003520-9cb1d2d359b8`
Grouped report: `Docs/researches/groups/group-003520-9cb1d2d359b8_research.md`

## `sources/bpf-next/drivers/xen/xen-pciback/conf_space.h`
- Purpose: shared type definitions and helper declarations for PCI config-space virtualization.
- Important symbols/configuration: `struct config_field` describes a virtualized register field with init/reset/release/read/write hooks; `struct config_field_entry` binds a field to a base offset and private data; interrupt-type flags classify INTx/MSI/MSI-X.
- Dependencies/integration: all pciback config-space source files consume these types; inline helpers add single fields or arrays of fields with optional base offsets.
- Risks: this header defines the callback ABI for all overlays, so size/offset assumptions must stay consistent across the implementation set.
- Study notes: `OFFSET(cfg_entry)` is the key convenience macro used throughout the subsystem to map a field definition into a concrete config-space address.
