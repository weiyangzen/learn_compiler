# Research: sources/bpf-next/drivers/mfd/intel-lpss-pci.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/intel-lpss-pci.c`
Purpose: PCI transport wrapper for Intel LPSS, analogous to the ACPI file but driven by PCI IDs and with a large SoC/device matrix.  
Important symbols/configuration: `quirk_ids[]` supplies per-system fixes like `QUIRK_IGNORE_RESOURCE_CONFLICTS` and `QUIRK_CLOCK_DIVIDER_UNITY`; many `intel_lpss_platform_info` presets describe clock rates and software-node properties; `intel_lpss_pci_ids[]` is the primary hardware binding table.  
Dependencies/integration/risk: uses PCI enablement, IRQ vector allocation, bus mastering, and then calls `intel_lpss_probe()`; runtime PM policy differs from ACPI path by doing `pm_runtime_put()`/`allow()`. Biggest maintenance risk is the huge ID table plus duplicated property blocks, which makes omissions or wrong SoC reuse easy.
