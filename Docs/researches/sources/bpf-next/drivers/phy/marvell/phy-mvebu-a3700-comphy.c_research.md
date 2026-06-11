# Research: sources/bpf-next/drivers/phy/marvell/phy-mvebu-a3700-comphy.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/marvell/phy-mvebu-a3700-comphy.c`
- Purpose: multi-protocol COMPHY mux/PHY driver for Armada 3700, covering SATA, USB3, PCIe, and Ethernet/SGMII/1000Base-X/2500Base-X across three lanes.
- Important symbols: `mvebu_a3700_comphy_modes[]` is the legal mode matrix; `mvebu_a3700_comphy_lane` stores lane mode/submode/inversion; `comphy_lane_reg_set()` abstracts direct vs indirect lane register access; large `gbe_phy_init[]`/`gbe_phy_init_fix[]` tables encode 40 MHz Ethernet tuning.
- Dependencies/integration: generic PHY `.set_mode/.power_on/.power_off`, DT child `reg` per lane, optional `"xtal"` clock to distinguish 25 vs 40 MHz, several MMIO regions named by resource.
- Risks: heavy dependence on magic register sequences copied from firmware/U-Boot; `mvebu_a3700_comphy_xlate()` assumes two phandle args and uses `args->args[1]` without local count checks; selector state is shared and protected only around the selector register, not around all lane programming.
- Study notes: probe powers every lane off to avoid bootloader dependence; actual hardware setup is deferred until `set_mode()` plus `power_on()`.
