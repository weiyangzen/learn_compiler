# Research: sources/bpf-next/arch/x86/pci/amd_bus.c

Source group: `group-000951-98975022f984`
Grouped report: `Docs/researches/groups/group-000951-98975022f984_research.md`

## `sources/bpf-next/arch/x86/pci/amd_bus.c`
- Purpose: AMD/Hygon-specific early host-bridge probing and PCI resource/NUMA discovery, mainly for older northbridge families, plus enabling AMD IO extended config space.
- Important symbols/configuration: `hb_probes[]` identifies supported legacy northbridges; `early_root_info_init()` populates `pci_root_infos` and resource windows from config-space registers; `pci_io_ecs_init()` enables `PCI_HAS_IO_ECS` and installs a CPU hotplug callback; `amd_postcore_init()` is the entry point.
- Dependencies: early direct PCI config access (`read_pci_config*`), MSRs (`TOP_MEM`, `TOP_MEM2`, `SYSCFG`, `NB_CFG`), AMD NB helpers (`amd_get_mmconfig_range`, `early_is_amd_nb`, `amd_nb_bus_dev_ranges`), range arithmetic, CPU hotplug, and `bus_numa` helpers.
- Integration role: supplements or replaces ACPI-derived root-bus information on older AMD systems, and enables type-1 extended config access through the CF8 mechanism on supported CPUs/chipsets.
- Risks: comments explicitly mark the legacy host-bridge probing path as “maintenance mode” and limited to older families. The resource extraction logic is register-layout-specific and manipulates overlapping MMIO/MMCFG/TOM/TOM2 regions by hand.
- Study notes: understand `pci_root_infos` from `bus_numa.c` first, then follow how this file seeds that list and the `PCI_HAS_IO_ECS` probe bit.
