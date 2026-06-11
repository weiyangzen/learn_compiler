# Research: sources/bpf-next/drivers/pci/setup-bus.c

Source group: `group-002964-3ab0c1be9f54`
Grouped report: `Docs/researches/groups/group-002964-3ab0c1be9f54_research.md`

## `sources/bpf-next/drivers/pci/setup-bus.c`
- Purpose: main PCI bridge-window sizing, resource assignment, optional reallocation, and bridge programming logic for the PCI hierarchy.
- Important symbols:
  - `struct pci_dev_resource`: per-resource tracking node with original state, optional growth (`add_size`), and alignment.
  - `pbus_select_window_for_type()` / `pbus_select_window()`: choose IO/MMIO/prefetch bridge windows based on resource flags and bridge capabilities.
  - `pdev_sort_resources()`: sorts assignable unassigned resources by alignment so large/alignment-heavy BARs go first.
  - `__assign_resources_sorted()`: core assignment engine; tries full assignment including optional growth, selectively releases conflicting assignments, restores saved state, retries required-only assignment, then optional reassign.
  - `pci_setup_bridge_io()`, `pci_setup_bridge_mmio()`, `pci_setup_bridge_mmio_pref()`: write bridge base/limit registers.
  - `pbus_size_io()` / `pbus_size_mem()`: compute required bridge window sizes/alignment, including hotplug reserve and child optional sizes.
  - `pci_assign_unassigned_root_bus_resources()`: multi-round root-bus recovery loop with optional `pci=realloc` behavior and bridge-window release escalation.
  - `pci_do_resource_release_and_resize()`: BAR resize/reassignment helper coordinating ReBAR changes with upstream bridge resizing.
- Dependencies: generic PCI resource APIs from `setup-res.c`, bridge/cardbus helpers, ACPI IOAPIC hookup, SR-IOV helpers, host bridge policy (`size_windows`, `preserve_config`), and architecture hooks like `pcibios_window_alignment()` / `pcibios_setup_bridge()`.
- Integration role: this is the policy engine that turns discovered BAR/window requirements into assigned resources and hardware-programmed bridge apertures.
- Risks:
  - Resource state is mutated speculatively and restored later; save/restore list correctness is critical.
  - Optional resources, hotplug reserves, and SR-IOV growth share the same machinery, so misclassification can waste space or starve required BARs.
  - Bridge-window release/retry logic is complex and depth-sensitive; regressions here can surface only on hotplug or fragmented hierarchies.
- Study notes: the flow is `size bridges -> optionally distribute spare space -> assign resources -> program bridges`; read `__assign_resources_sorted()` and `pci_assign_unassigned_root_bus_resources()` together.
