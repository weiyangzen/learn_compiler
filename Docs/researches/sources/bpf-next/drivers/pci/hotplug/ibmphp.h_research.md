# Research: sources/bpf-next/drivers/pci/hotplug/ibmphp.h

Source group: `group-002956-e8f3e5ebe53f`
Grouped report: `Docs/researches/groups/group-002956-e8f3e5ebe53f_research.md`

## `sources/bpf-next/drivers/pci/hotplug/ibmphp.h`
- Purpose: central interface/header for the IBM hotplug driver. It defines firmware data structures, controller/slot/resource models, hardware command/status constants, debug/logging macros, and cross-file function prototypes.
- Important symbols/configuration: EBDA parsing structures (`ebda_hpc_*`, `ebda_rsrc_*`, `rio_*`, `bus_info`), runtime models (`resource_node`, `bus_node`, `pci_func`, `slot`, `controller`), and HPC command/status macros such as `HPC_SLOT_ON`, `READ_ALLSTAT`, `SLOT_PRESENT()`, `CTLR_RESULT()`, `CURRENT_BUS_SPEED()`. `DEVICEENABLE`, `IOBRIDGE`, `MEMBRIDGE`, and default IRQ constants shape PCI programming behavior.
- Dependencies: imports generic hotplug/PCI register definitions and exports globals like `ibmphp_pci_bus`, `ibmphp_slot_head`, and `ibmphp_ebda_pci_rsrc_head` for use across `core`, `ebda`, `hpc`, and `pci` implementation files.
- Integration role: acts as the ABI contract inside the driver. The rest of the IBM hotplug files share these structures directly rather than hiding state behind opaque APIs.
- Risks: behavior is heavily encoded in magic values and bitfield macros tied to IBM firmware/HPC semantics; misuse of `slot_cap`, bus-speed encodings, or controller-type values would silently skew runtime decisions. The shared mutable structs are broad and loosely encapsulated, so cross-file invariants matter.
- Study notes: understanding the driver starts here. In particular, distinguish three layers: firmware inventory (`ebda_*`/`rio_*`), resource allocator model (`resource_node`/`bus_node`), and hotplug runtime objects (`slot`/`pci_func`/`controller`).
