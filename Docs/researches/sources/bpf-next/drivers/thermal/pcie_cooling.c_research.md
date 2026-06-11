# Research: sources/bpf-next/drivers/thermal/pcie_cooling.c

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/pcie_cooling.c`
- Purpose: exposes PCIe link speed throttling as a thermal cooling device, where higher cooling states map to lower PCIe link speeds.
- Important symbols/configuration: `COOLING_DEV_TYPE_PREFIX`; `pcie_cooling_get_max_level()`, `pcie_cooling_get_cur_level()`, `pcie_cooling_set_cur_level()`; `pcie_cooling_ops`; contiguous-speed `static_assert`s that validate enum arithmetic.
- Dependencies/integration: depends on PCI core bandwidth-control support (`pcie_set_target_speed()`, `cur_bus_speed`, `max_bus_speed`) and the thermal cooling-device API.
- Risks/study notes: arithmetic assumes `enum pci_bus_speed` values remain contiguous, which the `static_assert`s explicitly defend; the code assumes `port->subordinate` is valid, so callers must only register actual PCIe ports/bridges, not arbitrary devices.
