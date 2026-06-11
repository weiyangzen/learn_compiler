# Research: sources/bpf-next/drivers/net/dsa/realtek/Kconfig

Source group: `group-002374-c6a3426d862a`
Grouped report: `Docs/researches/groups/group-002374-c6a3426d862a_research.md`

## `sources/bpf-next/drivers/net/dsa/realtek/Kconfig`
Purpose: Kconfig hierarchy for Realtek DSA support, separating common family enablement from interface drivers and chip subdrivers.

- Important symbols: `NET_DSA_REALTEK`, `NET_DSA_REALTEK_MDIO`, `NET_DSA_REALTEK_SMI`, `NET_DSA_REALTEK_RTL8365MB`, `NET_DSA_REALTEK_RTL8366RB`, `NET_DSA_REALTEK_RTL8366RB_LEDS`.
- Dependencies: common family selects `FIXED_PHY`, `IRQ_DOMAIN`, `REALTEK_PHY`, `REGMAP`; subdrivers depend on at least one interface transport (`SMI` or `MDIO`).
- Integration role: establishes a layered build model: common DSA core, one or more transports, one or more chip drivers.
- Risks: chip subdrivers can be enabled only if at least one transport is enabled; this is intentional but easy to misconfigure.
- Study notes: unlike QCA, Realtek splits transport and chip logic more explicitly in Kconfig.
