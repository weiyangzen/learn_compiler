# Research: sources/bpf-next/drivers/pci/hotplug/cpcihp_generic.c

Source group: `group-002955-9f6c1f573320`
Grouped report: `Docs/researches/groups/group-002955-9f6c1f573320_research.md`

## `sources/bpf-next/drivers/pci/hotplug/cpcihp_generic.c`
- Purpose: generic CompactPCI host controller using a simple port-I/O readable `#ENUM` bit plus a user-specified bridge and slot range.
- Important symbols/config: module params `debug`, `bridge`, `first_slot`, `last_slot`, `port`, `enum_bit`; parser `validate_parameters()`; controller callback `query_enum()`.
- Integration role: minimal platform driver that instantiates `cpci_hp_controller`, finds the subordinate bus below the configured bridge device, registers the bus with the CompactPCI core, and starts polling-mode hotplug management.
- Dependencies: `cpci_hotplug` core APIs, `request_region()` for the port, and PCI lookup `pci_get_domain_bus_and_slot()`.
- Risks: all topology is user-supplied and lightly validated; domain is hardcoded to 0; cleanup path does not release the requested I/O region on some early init failures after `request_region()`.
- Study notes: this is a thin adapter. Its operational semantics are almost entirely inherited from `cpci_hotplug_core.c`.
