# Research: sources/bpf-next/drivers/pci/pci-sysfs.c

Source group: `group-002959-2c8b6a13e351`
Grouped report: `Docs/researches/groups/group-002959-2c8b6a13e351_research.md`

## `sources/bpf-next/drivers/pci/pci-sysfs.c`
- Purpose: implements the PCI sysfs surface for devices and buses, including scalar attributes, binary config/ROM/resource files, rescans/removal/reset, BAR resizing, and optional mmap/legacy access.
- Important symbols: attribute generators like `pci_config_attr`; device attrs such as `resource`, `irq`, link info, `enable`, `msi_bus`, `d3cold_allowed`; binary config file handlers `pci_read_config()`/`pci_write_config()`; resource-file creation `pci_create_resource_files()` and teardown; ROM access handlers; reset and reset-method controls; `resourceN_resize`; group tables `pci_dev_groups`, `pci_dev_attr_groups`, `pci_bus_groups`, `pcibus_groups`.
- Dependencies/config: broad ties into PM runtime, security lockdown, sysfs bin attributes, VGA arbitration, OF, ACPI-only power attrs, DMI/ACPI naming groups, SR-IOV/AER/ASPM/DOE/TSM optional groups, and arch-dependent legacy/mmap hooks.
- Integration role: this is the primary user-kernel management interface for PCI topology and low-level device access; late init backfills sysfs resource files for already-enumerated devices and creates per-bus legacy files where supported.
- Risks/study notes: many writable interfaces can materially alter hardware state; config writes and resource mmaps are powerful and only partially constrained by capabilities/lockdown; BAR resize temporarily disables memory decode, removes/recreates resource files, and reassigns bus resources; resource exposure is skipped for `non_mappable_bars`; useful study split is scalar attrs vs binary files vs hotplug/reset/resizing controls.
