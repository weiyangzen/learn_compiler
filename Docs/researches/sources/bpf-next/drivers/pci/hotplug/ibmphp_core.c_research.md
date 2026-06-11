# Research: sources/bpf-next/drivers/pci/hotplug/ibmphp_core.c

Source group: `group-002956-e8f3e5ebe53f`
Grouped report: `Docs/researches/groups/group-002956-e8f3e5ebe53f_research.md`

## `sources/bpf-next/drivers/pci/hotplug/ibmphp_core.c`
- Purpose: main IBM hotplug driver module logic. It initializes firmware/resource state, registers hotplug slot ops, validates slot operations, powers slots on/off, configures/unconfigures cards, and updates PCI hotplug core state.
- Important symbols/configuration: module param `debug`; slot-op entry points `enable_slot()`, `ibmphp_disable_slot()`, attention/latch/power/query helpers; `init_ops()` seeds controller revision/options and powers off empty-but-powered slots; `ibm_configure_device()` and `ibm_unconfigure_device()` synchronize configured `pci_func` objects with the Linux PCI core.
- Dependencies: consumes EBDA/resource/HPC layers through `ibmphp_access_ebda()`, `ibmphp_rsrc_init()`, `ibmphp_hpc_readslot/writeslot()`, `ibmphp_configure_card()`, `ibmphp_unconfigure_card()`, and the global slot list. It also relies on x86 IRQ-routing helpers (`pcibios_get_irq_routing_table`, `IO_APIC_get_PCI_irq_vector`).
- Integration role: orchestrator between firmware-described slot topology, controller-side power/bus-mode operations, allocator logic in `ibmphp_pci.c`, and generic kernel hotplug registration. This is the file that turns low-level status bits into user-visible slot actions.
- Risks: `bus_structure_fixup()` manually allocates temporary `pci_bus`/`pci_dev` structs and scans buses to work around missing kernel bus objects; this is fragile and architecture-specific. `enable_slot()` has many partial-failure branches where hardware state, resource state, and kernel enumeration must stay aligned. `ibmphp_init_devno()` depends on BIOS IRQ-routing tables being present and trustworthy.
- Study notes: the enable flow is `validate -> blink attention -> maybe set bus mode -> check limitations -> power on -> configure allocator model -> enumerate with PCI core`. The disable flow mirrors that, but with special handling for surprise latch/power-fault removal via `slot->flag`.
