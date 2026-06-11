# Research: sources/bpf-next/drivers/net/mdio/mdio-mscc-miim.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-mscc-miim.c`
Purpose: Microsemi/Microchip MIIM bus controller driver with optional PHY reset register block and programmable bus clock.

Important symbols/config: `mscc_miim_setup()` shared initializer, busy/pending poll helpers, reset routine using `info->phy_reset_offset/bits`, optional `clock-frequency`, and two match-data variants (`ocelot`, `lan966x`). `ignore_read_errors` exists in the core struct but probe passes `false`.

Dependencies/integration: Uses regmap-based resource mapping helpers from Ocelot MFD code, optional reset control, optional clock, and `of_mdiobus_register()`. Also exports `mscc_miim_setup()` for reuse.

Risks: Reset semantics depend on match-data-provided register polarity and bit layout. Poll helper uses a custom macro to fall back to atomic polling when high-res timers are absent. Study notes: distinguish the reusable setup function from the platform probe-specific clock/reset logic.
