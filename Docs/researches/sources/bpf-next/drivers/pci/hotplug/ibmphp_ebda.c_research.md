# Research: sources/bpf-next/drivers/pci/hotplug/ibmphp_ebda.c

Source group: `group-002956-e8f3e5ebe53f`
Grouped report: `Docs/researches/groups/group-002956-e8f3e5ebe53f_research.md`

## `sources/bpf-next/drivers/pci/hotplug/ibmphp_ebda.c`
- Purpose: parses IBM firmware tables in the EBDA and reconstructs the driver’s model of controllers, slots, bus capabilities, and preallocated PCI resources. It also registers slot objects with the PCI hotplug core and optionally binds PCI-type controllers via a small `pci_driver`.
- Important symbols/configuration: `ibmphp_access_ebda()` walks EBDA blocks, recognizes hot-swap (`0x4853`) and RIO (`0x4752`) tables, and dispatches to `ebda_rsrc_controller()`, `ebda_rsrc_rsrc()`, and `ebda_rio_table()`. Helper families build chassis/expansion-box naming (`combine_wpg_for_*`, `create_file_name()`), slot lists, and `bus_info` records. `id_table` plus `ibmphp_register_pci()`/`ibmphp_probe()` support controller type `1`.
- Dependencies: uses raw `ioremap`/`readb/readw/readl` against BIOS memory, list management, PCI hotplug registration, and many symbols from `ibmphp.h`. Runtime output feeds the rest of the driver through globals `ibmphp_slot_head`, `ibmphp_ebda_pci_rsrc_head`, and internal controller lists.
- Integration role: authoritative discovery stage. Everything later assumes these parsed structures are correct: slot numbering, controller type, bus capability limits, resource windows, and physical naming all originate here.
- Risks: this code trusts legacy firmware layout and many hard-coded offsets/signatures. A malformed or unexpected EBDA table yields `-ENODEV` or partially built state. Error unwinding is uneven: some intermediate allocations/lists may persist until module unload. `create_file_name()` returns a static buffer, so name generation is not reentrant and is only safe because registration is done serially here.
- Study notes: pay attention to the separation between controller descriptors (`ebda_hpc_*`) and the hotplug slot objects (`struct slot`). The file first parses firmware into controller/bus metadata, then instantiates runtime slot objects and registers them.
