# Research: sources/bpf-next/drivers/pci/hotplug/shpchp_core.c

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/shpchp_core.c`
Purpose: SHPC driver front end that probes SHPC-capable bridges, initializes per-slot hotplug objects, caches initial status values, and exposes slot ops to the generic hotplug core. Dependencies/integration: calls `shpc_init()`, creates/removes controller sysfs files, uses `init_slots()` to register one hotplug slot per hardware slot, and marks `pdev->shpc_managed`; risks are partial-init cleanup complexity, dependence on ACPI firmware ownership refusal, and fallback-to-saved-status behavior masking transient hardware read failures.
