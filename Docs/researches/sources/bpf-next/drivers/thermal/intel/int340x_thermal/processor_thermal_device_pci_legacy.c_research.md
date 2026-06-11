# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_device_pci_legacy.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_device_pci_legacy.c`
- Purpose: PCI driver for older processor thermal devices, especially Baytrail/Braswell-era variants, layering legacy processor thermal support with optional IOSF auxiliary DTS and basic MMIO features.
- Key symbols: probe enables PCI, calls `proc_thermal_add()`, optionally initializes `intel_soc_dts_iosf` with MSI for BSW, then attaches MMIO helpers via `proc_thermal_mmio_add()`.
- Dependencies/integration: older PCI ID table, shared processor-thermal core, IOSF DTS library, optional MSI path only for BSW auxiliary sensors.
- Risks/study notes: the empty `else { }` block is a notable dead branch; unlike the newer PCI driver, there is no extra MMIO thermal zone or complex interrupt multiplexing.
