# Research: sources/bpf-next/drivers/pci/hotplug/acpi_pcihp.c

Source group: `group-002954-05bff8eb8c7e`
Grouped report: `Docs/researches/groups/group-002954-05bff8eb8c7e_research.md`

## `sources/bpf-next/drivers/pci/hotplug/acpi_pcihp.c`
- Purpose: common ACPI helper code for PCI hotplug platforms, especially firmware handoff (`OSHP`) and detection of ejectable PCI slots.
- Important symbols/config: `acpi_get_hp_hw_control_from_firmware()`, `acpi_pci_check_ejectable()`, `acpi_pci_detect_ejectable()`, internal `acpi_run_oshp()`, and debug knob `debug_acpi`.
- Dependencies/integration: uses PCI host-bridge ACPI root lookup (`acpi_pci_find_root()`), bridge-handle lookup, `_OSC` state from the root bridge, and ACPI namespace walking to find `_EJ0`/`_RMV` ejectable devices.
- Risks/study notes: the code explicitly notes that walking up the ACPI hierarchy to find `OSHP` is “suspect” per the PCI Firmware Spec; failure to obtain OSHP control is non-fatal to kernel boot but blocks OS-side SHPC hotplug ownership.
