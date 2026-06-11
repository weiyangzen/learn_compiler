# Research: sources/bpf-next/drivers/pci/hotplug/ibmphp_pci.c

Source group: `group-002956-e8f3e5ebe53f`
Grouped report: `Docs/researches/groups/group-002956-e8f3e5ebe53f_research.md`

## `sources/bpf-next/drivers/pci/hotplug/ibmphp_pci.c`
- Purpose: IBM driver PCI resource allocator/configurator. It inspects card BAR requirements, allocates IO/MEM/PFMEM windows from the driver’s resource database, programs devices and PCI-PCI bridges, and reverses those allocations on hot-remove.
- Important symbols/configuration: `ibmphp_configure_card()` is the top-level per-card configurator; `configure_device()` handles normal/multifunction endpoints; `configure_bridge()` programs PPB windows and creates child-bus resource records; `scan_behind_bridge()` sums subordinate requirements; `ibmphp_unconfigure_card()` and its `unconfigure_boot_*` helpers reclaim resources even for cards present at boot.
- Dependencies: relies on the resource allocator APIs declared in `ibmphp.h` (`ibmphp_check_resource`, `ibmphp_add_resource`, `ibmphp_remove_resource`, `ibmphp_find_res_bus`, `ibmphp_remove_bus`, `ibmphp_add_pfmem_from_mem`), on global `ibmphp_pci_bus` for config-space access, and on bus/slot metadata from EBDA parsing.
- Integration role: sits between hotplug policy (`ibmphp_core.c`) and actual PCI core enumeration. It decides whether a card can fit electrically/resource-wise and leaves behind a `pci_func` chain that `ibmphp_core.c` later turns into kernel `pci_dev` objects.
- Risks: bridge programming is fragile. `configure_bridge()` computes `devfn` as `PCI_DEVFN(func->function, func->device)`, which appears reversed relative to the rest of the file and merits scrutiny. The code explicitly does not support nested bridges or VGA-class devices. BAR sizing/programming is done by writing `0xffffffff`, and 64-bit BAR handling is effectively truncated to low 32 bits. Error cleanup is partial and list-heavy, so mis-synchronization between resource state and programmed hardware is a real concern.
- Study notes: there are two separate remove paths: one for cards the driver configured itself and another “boot card” path that reconstructs allocations from live config space because no `pci_func` allocation history exists. Understanding that distinction is key to following cleanup behavior.
