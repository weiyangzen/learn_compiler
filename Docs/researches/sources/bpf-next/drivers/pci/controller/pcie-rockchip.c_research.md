# Research: sources/bpf-next/drivers/pci/controller/pcie-rockchip.c

Source group: `group-002952-23ac3cb66154`
Grouped report: `Docs/researches/groups/group-002952-23ac3cb66154_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-rockchip.c`
- Purpose: Shared Rockchip PCIe helper layer for DT/resource parsing, reset/PHY/clock bring-up, PHY lookup, PHY teardown, and region-0 reprogramming for configuration transactions.
- Important symbols/configuration: `rockchip_pcie_parse_dt()` is the common resource loader for both RC and EP modes, handling different required memory resources (`axi-base` vs `mem-base`), APB base, PHYs, resets, GPIOs, lane count, and link generation. `rockchip_pcie_init_port()` performs reset sequencing, mode selection, training/conf enable bits, PHY power-on, PLL lock polling, and final core reset release.
- Dependencies: `pcie-rockchip.h`, resets, bulk clocks, GPIO, OF properties, PHY framework, platform resources.
- Integration role: This is the common substrate both `pcie-rockchip-host.c` and `pcie-rockchip-ep.c` build on; it encapsulates hardware bring-up independent of PCI host vs endpoint role.
- Risks: `rockchip_pcie_get_phys()` requires either one legacy PHY or all per-lane PHYs; partial lane PHY presence is not tolerated. `rockchip_pcie_init_port()` powers on all four PHY slots up front and relies on later logic to power unused lanes off. Region-0 config-access reprogramming in `rockchip_pcie_cfg_configuration_accesses()` mutates shared outbound state, so callers must serialize config traffic externally.
- Study notes: Read this before either host or endpoint file; it explains shared fields like `is_rc`, `phys[]`, reset arrays, and clock handling.
