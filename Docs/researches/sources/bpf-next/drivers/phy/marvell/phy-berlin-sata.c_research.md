# Research: sources/bpf-next/drivers/phy/marvell/phy-berlin-sata.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/marvell/phy-berlin-sata.c`
- Purpose: Marvell Berlin SATA PHY provider; exposes one generic PHY per DT child and programs SATA-specific vendor registers on power-on.
- Important symbols: `phy_berlin_priv` holds shared MMIO/clock/lock state; `phy_berlin_desc` maps each child `reg` to a power bit and lane index; `phy_berlin_sata_reg_setbits()` is the indirect register writer; `BG2_PHY_BASE` vs `BG2Q_PHY_BASE` comes from compatible.
- Dependencies/integration: Linux generic PHY, DT child nodes, one clock, memory resource, `devm_of_phy_provider_register()` with custom `phy_berlin_sata_phy_xlate()`.
- Risks: `of_get_child_count()` counts disabled children but probe populates only available ones, so `priv->phys[i]` can remain `NULL` and later be dereferenced in `phy_berlin_sata_phy_xlate()`; clock enable return values are ignored; no `args_count` validation before reading `args->args[0]`.
- Study notes: power-on sequence explicitly configures MBUS sizes, 25 MHz refclk, 6 Gbps max generation, 40-bit width, and Gen3 controller speed via `PORT_SCR_CTL`.
