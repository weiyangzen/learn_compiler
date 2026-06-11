# Research: sources/bpf-next/drivers/net/ethernet/ti/davinci_mdio.c

Source group: `group-002667-a5862975ae1d`
Grouped report: `Docs/researches/groups/group-002667-a5862975ae1d_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/davinci_mdio.c`
- Purpose: DaVinci/CPSW MDIO bus driver with both normal controller mode and manual bitbang mode for newer SoCs.
- Important symbols: `struct davinci_mdio_data`; hardware accessors `davinci_mdio_read()/write()`; manual-mode callbacks `davinci_set_mdc/mdio_*`; reset/common init in `davinci_mdio_common_reset()`.
- Configuration: DT requires `bus_freq`; OF match data can set autosuspend delay; `k3_mdio_socinfo` forces `manual_mode` on several K3 families.
- Dependencies: MII bus core, PHYLIB, `mdio-bitbang`, runtime PM, clock framework, OF MDIO registration, and controller register layout in `struct davinci_mdio_regs`.
- Integration role: shared MDIO provider for TI Ethernet controllers. It registers an `mii_bus`, scans/creates PHYs, and hides controller quirks from MAC drivers.
- Risks: access paths depend on PM runtime for every transaction; `wait_for_user_access()` includes controller re-enable recovery because EMAC soft reset may clobber MDIO state; DT child-PHY handling changes scan behavior via `skip_scan`.
- Study notes: there are effectively two buses here: a native user-access bus and a mdiobb-based bus using the same hardware pins in manual mode.
