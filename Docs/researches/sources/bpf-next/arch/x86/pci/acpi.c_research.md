# Research: sources/bpf-next/arch/x86/pci/acpi.c

Source group: `group-000951-98975022f984`
Grouped report: `Docs/researches/groups/group-000951-98975022f984_research.md`

## `sources/bpf-next/arch/x86/pci/acpi.c`
- Purpose: ACPI-facing x86 PCI root-bridge support, resource preparation, MMCFG setup/teardown, ACPI IRQ init, and removable/tunneled PCIe device heuristics.
- Important symbols/configuration: `pci_use_crs`, `pci_use_e820`, and `pci_ignore_seg` are global policy knobs influenced by DMI quirks and kernel cmdline flags; `pci_crs_quirks[]` encodes platform overrides; `setup_mcfg_map()`/`teardown_mcfg_map()` are active under `CONFIG_PCI_MMCONFIG`.
- Dependencies: ACPI root scanning (`acpi_pci_root_create`, `acpi_pci_probe_root_resources`), DMI, NUMA helpers, raw MMCFG ops (`pci_mmconfig_insert/delete`, `raw_pci_ext_ops`), PCIe topology helpers, firmware node properties, and IRQ routing hooks.
- Integration role: central x86 ACPI PCI root implementation. It decides whether to trust `_CRS`, how to clip against E820, whether `_SEG` is honored, sets bus NUMA nodes, populates root resources, and initializes ACPI-based PCI IRQ routing.
- Risks: policy is intentionally heuristic-heavy. Resource handling changes based on BIOS year, DMI, and command-line precedence; USB4/Thunderbolt removability detection mixes firmware property checks with Intel PCI ID fallback; MMCFG failures are non-fatal but reduce extended config access.
- Study notes: separate the file into three concerns while reading: `_CRS`/E820 policy, PCIe removability heuristics, and ACPI root-bridge lifecycle.
