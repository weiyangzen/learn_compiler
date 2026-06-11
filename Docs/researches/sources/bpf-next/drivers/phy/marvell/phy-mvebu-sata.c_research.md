# Research: sources/bpf-next/drivers/phy/marvell/phy-mvebu-sata.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/marvell/phy-mvebu-sata.c`
- Purpose: simple mvebu SATA PHY on/off driver with no mode switching or calibration.
- Important symbols: `SATA_PHY_MODE_2` power bits force TX/RX/PLL/IVREF up; `SATA_IF_CTRL` `CTRL_PHY_SHUTDOWN` gates the block; `priv` carries one clock and one base.
- Dependencies/integration: generic PHY provider, named `"sata"` clock, one MMIO resource, built in via `builtin_platform_driver`.
- Risks: ignores `clk_prepare_enable()` return values and does no readiness polling; functionality assumes fixed hardware defaults beyond the two touched registers.
- Study notes: probe powers the PHY off immediately because boot firmware may have left it enabled.
