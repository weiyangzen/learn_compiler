# Research: sources/bpf-next/drivers/pci/hotplug/cpci_hotplug_pci.c

Source group: `group-002955-9f6c1f573320`
Grouped report: `Docs/researches/groups/group-002955-9f6c1f573320_research.md`

## `sources/bpf-next/drivers/pci/hotplug/cpci_hotplug_pci.c`
- Purpose: CompactPCI PCI-config-space helpers for LED/CSR access and PCI device enumeration/removal.
- Important symbols: hot-swap capability discovery via `PCI_CAP_ID_CHSWP`; helpers `cpci_get_hs_csr`, `cpci_check_and_clear_ins`, `cpci_check_ext`, `cpci_clear_ext`, `cpci_led_on/off`; hotplug actions `cpci_configure_slot()` / `cpci_unconfigure_slot()`.
- Integration role: hardware-neutral PCI-side implementation used by `cpci_hotplug_core.c` after the controller layer detects an event.
- Dependencies: PCI config helpers, `pci_scan_slot`, `pci_hp_add_bridge`, `pci_assign_unassigned_bridge_resources`, `pci_bus_add_devices`, and remove path `pci_stop_and_remove_bus_device`.
- Risks: success/failure conventions are inconsistent across helpers (`0/1` vs `0/-ENODEV`); device discovery assumes slot function 0 is a good anchor; bridge hotplug support is limited to what PCI core scanning can infer.
- Study notes: this file is the right place to inspect actual BAR/bridge enumeration side effects for CompactPCI.
