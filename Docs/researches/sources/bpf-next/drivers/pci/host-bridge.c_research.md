# Research: sources/bpf-next/drivers/pci/host-bridge.c

Source group: `group-002954-05bff8eb8c7e`
Grouped report: `Docs/researches/groups/group-002954-05bff8eb8c7e_research.md`

## `sources/bpf-next/drivers/pci/host-bridge.c`
- Purpose: small host-bridge utility layer for locating the root host bridge for a bus/device and translating between CPU resources and PCI bus regions.
- Important symbols/config: `pci_find_host_bridge()`, `pci_get_host_bridge_device()`, `pci_put_host_bridge_device()`, `pci_set_host_bridge_release()`, `pcibios_resource_to_bus()`, and `pcibios_bus_to_resource()`.
- Dependencies/integration: walks `pci_bus->parent` to the root bus, then uses the root bridge’s `struct pci_host_bridge` window list and per-window offsets for address translation.
- Risks/study notes: translation depends on `bridge->windows` accurately describing the host bridge aperture layout; if no matching window is found, offset stays zero, so callers effectively get identity translation.
