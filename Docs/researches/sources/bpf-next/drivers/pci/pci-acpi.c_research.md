# Research: sources/bpf-next/drivers/pci/pci-acpi.c

Source group: `group-002959-2c8b6a13e351`
Grouped report: `Docs/researches/groups/group-002959-2c8b6a13e351_research.md`

## `sources/bpf-next/drivers/pci/pci-acpi.c`
- Purpose: main ACPI-to-PCI integration layer for firmware-described PCI topology, hotplug policy, power states, reset, wake, ECAM discovery, and ACPI companion binding.
- Important symbols: `pci_acpi_dsm_guid`; `_CBA`/`acpi_pci_root_get_mcfg_addr()`; `_DSM` preserve-config via `pci_acpi_preserve_config()`; `_HPX`/`_HPP` parsing and programming (`hpx_type0/1/2/3`, `acpi_run_hpx()`, `pci_acpi_program_hp_params()`); ACPI reset via `pci_dev_acpi_reset()`; ACPI PM helpers such as `acpi_pci_choose_state()`, `acpi_pci_set_power_state()`, `acpi_pci_get_power_state()`, `acpi_pci_wakeup()`, `acpi_pci_need_resume()`.
- Dependencies/config: heavily gated by `CONFIG_ACPI`; ARM64/RISC-V and quirk-only paths add root-resource lookup and ACPI-root scanning; depends on PCI core, hotplug, MSI, PM runtime/QoS, ACPI namespace evaluation, ECAM mapping, IRQ domains.
- Integration role: feeds firmware policy into core PCI enumeration and PM. Root bridge scanning on ARM64/RISC-V uses `pci_acpi_scan_root()`, normal device setup/teardown uses `pci_acpi_setup()`/`pci_acpi_cleanup()`, and host bridge MSI domains are bridged through `pci_msi_register_fwnode_provider()` plus `pci_host_bridge_acpi_msi_domain()`.
- Risks/study notes: ACPI package parsing is strict and firmware-sensitive; `_HPX` type 3 only supports limited config-space locations and ignores DVSEC/vendor-cap cases; bridge D3 decisions depend on `_S0W`, `_PRW`, and `HotPlugSupportInD3`; companion lookup hook is global and serialized by `pci_acpi_companion_lookup_sem`; good study path is root scan -> bus add -> per-device setup -> PM/reset helpers.
