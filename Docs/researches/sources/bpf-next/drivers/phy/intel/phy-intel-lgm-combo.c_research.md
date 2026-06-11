# Research: sources/bpf-next/drivers/phy/intel/phy-intel-lgm-combo.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/intel/phy-intel-lgm-combo.c`
- Purpose: Lightning Mountain ComboPHY driver handling PCIe, XPCS/RXAUI, or SATA modes across one or two internal PHY slices, including aggregation/dual-lane mode and optional RX adaptation calibration.
- Important symbols/configuration: `struct intel_combo_phy`, `struct intel_cbphy_iphy`, `intel_cbphy_set_mode()`, `intel_cbphy_init()/exit()`, `intel_cbphy_calibrate()`, `intel_cbphy_fwnode_parse()`. Fwnode properties `intel,phy-mode`, `intel,aggregation`, `intel,syscfg`, and `intel,hsio` define topology.
- Dependencies/integration: Requires syscfg/hsiocfg regmaps referenced from firmware, clock/reset controls, app/core MMIO windows, and generic PHY instances created per internal slice. PCIe mode also controls pad refclk gating via shared syscfg bits.
- Risks/study notes: Shared `init_cnt` and the aggregated-mode helper mean one consumer can implicitly manipulate the second lane. The mode is fixed per ComboPHY instance from firmware, not dynamically per xlate request. Calibration only applies to XPCS mode.
