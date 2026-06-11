# Research: sources/bpf-next/drivers/perf/hisilicon/hisi_pcie_pmu.c

Source group: `group-002970-247df7ebefe4`
Grouped report: `Docs/researches/groups/group-002970-247df7ebefe4_research.md`

## `sources/bpf-next/drivers/perf/hisilicon/hisi_pcie_pmu.c`
Implements a HiSilicon PCIe PMU as a PCI driver over a Huawei RCiEP device, with up to 8 counters and support for both primary and “ext” counters to represent paired latency/bandwidth metrics. Important symbols are the event/filter extractors from `config/config1/config2`, `HISI_PCIE_EVENT_CTRL` field construction in `hisi_pcie_pmu_get_event_ctrl_val()`, counter sharing for identical event+filter groups, and per-device identity/BDF range sysfs attributes. Dependencies are PCI BAR2 MMIO, MSI, perf, and CPU hotplug; integration role is direct PCI probe plus IRQ registration and perf PMU registration. Risks/study notes: grouping logic intentionally reuses one hardware counter for multiple perf events if their fully expanded event-control values match; filter validation can reject requestor IDs outside the monitored root-port range; `pcim_iomap_regions()` is called but BAR mapping later uses `pci_ioremap_bar()` manually, which is redundant/lifetime-sensitive.
