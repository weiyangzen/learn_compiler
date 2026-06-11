# Research: sources/bpf-next/include/linux/pci-bwctrl.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pci-bwctrl.h`
Purpose: PCIe thermal/bandwidth cooling-device interface. Important symbols are `pcie_cooling_device_register()` and `_unregister()`, enabled only under `CONFIG_PCIE_THERMAL`. Dependency is `pci.h`; integration role is narrow coupling between PCIe port throttling/bandwidth control and thermal framework registration. Study note: disabled-config behavior is a clean NULL/no-op stub, so call sites can stay simple.
