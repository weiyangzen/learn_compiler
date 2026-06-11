# Research: sources/bpf-next/drivers/phy/st/phy-spear1310-miphy.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/st/phy-spear1310-miphy.c`
- Purpose: SPEAr1310 SATA/PCIe MiPHY switch/configuration driver.
- Important symbols: `spear1310_miphy_xlate()` captures the requested mode from phandle args; only PCIe mode has visible init/exit handlers (`spear1310_miphy_pcie_init/exit()`), which program misc syscon bits based on `phy-id`.
- Dependencies/config: DT must provide `misc` syscon phandle and `phy-id`; mode is passed by consumer via phandle args.
- Integration role: exposes one PHY that can be consumed either as SATA or PCIe, but visible programming support is PCIe-only.
- Risks/study notes: SATA enum value exists but has no init/exit implementation in this file, so SATA mode likely relies on defaults or is incomplete here. `priv->mode` is global per provider, so multiple distinct consumers requesting different modes would conflict.
