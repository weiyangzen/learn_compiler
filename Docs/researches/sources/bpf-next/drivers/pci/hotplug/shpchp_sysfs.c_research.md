# Research: sources/bpf-next/drivers/pci/hotplug/shpchp_sysfs.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/hotplug/shpchp_sysfs.c`
- Purpose: exposes a `ctrl` sysfs file summarizing free bridge resources (mem, prefetchable mem, I/O, spare bus numbers) under the hotplug controller’s PCI device.
- Important symbols/config: `show_ctrl()` walks `pdev->subordinate` resources with `pci_bus_for_each_resource()` and reports the first unallocated bus-number hole.
- Dependencies/integration/risk: thin sysfs glue via `device_create_file()` / `device_remove_file()`. Output is informational only and inherently racy relative to concurrent enumeration/resource changes.
