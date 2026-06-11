# Research: sources/bpf-next/drivers/pci/pci-label.c

Source group: `group-002959-2c8b6a13e351`
Grouped report: `Docs/researches/groups/group-002959-2c8b6a13e351_research.md`

## `sources/bpf-next/drivers/pci/pci-label.c`
- Purpose: exports firmware-provided human-readable PCI device labels and instance numbers to sysfs, preferring ACPI `_DSM` naming and falling back to SMBIOS type 41.
- Important symbols: ACPI presence check `device_has_acpi_name()`; SMBIOS lookup `find_smbios_instance_string()` with `pci_dev_smbios_attr_group`; ACPI fetch path `dsm_get_label()` plus UTF-16 buffer conversion in `dsm_label_utf16s_to_utf8s()` and `pci_dev_acpi_attr_group`.
- Dependencies/config: ACPI paths require `CONFIG_ACPI` and the shared `pci_acpi_dsm_guid`; SMBIOS paths require `CONFIG_DMI`; exported only through sysfs attribute groups.
- Integration role: supplies optional device identity metadata for userspace naming/orchestration tools without affecting enumeration or driver binding.
- Risks/study notes: malformed or missing DSM packages just suppress attributes; ACPI accepts either string or buffer for the label payload; SMBIOS matching is exact on segment/bus/devfn; SMBIOS attributes are hidden whenever an ACPI naming DSM exists, so ACPI always wins.
