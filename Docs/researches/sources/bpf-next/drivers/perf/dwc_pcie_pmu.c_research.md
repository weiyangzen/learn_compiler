# Research: sources/bpf-next/drivers/perf/dwc_pcie_pmu.c

Source group: `group-002970-247df7ebefe4`
Grouped report: `Docs/researches/groups/group-002970-247df7ebefe4_research.md`

## `sources/bpf-next/drivers/perf/dwc_pcie_pmu.c`
Provides a DesignWare PCIe PMU exposed as a platform device layered on top of matching root-port PCI devices with a Synopsys RAS DES VSEC. Important symbols are the split event model (`DWC_PCIE_TIME_BASE_EVENT` vs `DWC_PCIE_LANE_EVENT`), sysfs format fields (`eventid/type/lane`), global singleton tracking for discovered PCI devices, and group validation that allows at most one time-based event plus unique lane events. It depends on PCI config-space access, DWC VSEC IDs from `<linux/pcie-dwc.h>`, platform devices, perf, and CPU hotplug. Integration role: init scans existing PCI devices, registers a bus notifier for hotplug, spawns synthetic platform devices, then the platform driver registers a perf PMU per root port. Risks/study notes: `dwc_pcie_pmu_probe()` does `pci_dev_put(pdev)` and then stores/uses `pdev`, which is lifetime-sensitive; time-based counters are shared singleton hardware state; lane counters are destructive reads with manual clear semantics.
