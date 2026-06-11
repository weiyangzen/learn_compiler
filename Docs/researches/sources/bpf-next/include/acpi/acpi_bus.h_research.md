# Research: sources/bpf-next/include/acpi/acpi_bus.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/acpi_bus.h`
- Purpose: Linux ACPI bus/device model header, exposing device structures, scan/hotplug hooks, device-property plumbing, power/wakeup helpers, and many cross-subsystem ACPI utility declarations.
- Important symbols: core structs `acpi_device`, `acpi_driver`, `acpi_scan_handler`, `acpi_hotplug_context`, `acpi_pci_root`, `acpi_device_data`, `acpi_device_software_nodes`; helpers/macros such as `acpi_evaluate_dsm_typed`, `ACPI_INIT_DSM_ARGV4`, `module_acpi_driver`, `for_each_acpi_consumer_dev`, `for_each_acpi_dev_match`, `acpi_dev_uid_match`.
- Dependencies/integration: ties ACPICA handles/objects to Linux `struct device`, `fwnode_handle`, PM, procfs, notifier chains, DMA/IOMMU, PCI, and software-node/property frameworks; large parts are gated by `CONFIG_ACPI`, `CONFIG_PM`, `CONFIG_X86`, and other Kconfig options.
- Risks/study notes: this file mixes plain API, inline policy, and Kconfig stubs, so behavior differs materially by build; several structs use C bitfields and list heads heavily; `acpi_set_device_status()` writes through a cast to `u32 *`, so layout assumptions of `struct acpi_device_status` matter.
