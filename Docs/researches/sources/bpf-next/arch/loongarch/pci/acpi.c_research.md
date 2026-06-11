# Research: sources/bpf-next/arch/loongarch/pci/acpi.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/pci/acpi.c`
- Purpose: ACPI-backed PCI root bridge setup, ECAM mapping, and root-bus scanning for LoongArch.
- Important symbols: `pcibios_root_bridge_prepare()`, `acpi_prepare_root_resources()`, `arch_pci_ecam_create()`, `pci_acpi_setup_ecam_mapping()`, and `pci_acpi_scan_root()`.
- Dependencies/integration: ties ACPI root objects to `pci_host_bridge`, uses MCFG/ECAM helpers, resource windows, NUMA node placement, and Loongson-specific ECAM defaults.
- Risks: resource translation may rewrite MEM windows with `mcfg_addr` high bits when firmware omits `PCIH`; nonstandard `bus_shift` handling computes synthetic ECAM windows and is easy to mis-size.
- Study notes: `pci_root_info` extends generic ACPI root info with a config window pointer; follow lifetime via `release_info`.
