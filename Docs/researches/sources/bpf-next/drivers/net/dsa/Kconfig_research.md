# Research: sources/bpf-next/drivers/net/dsa/Kconfig

Source group: `group-002364-21e3c301999c`
Grouped report: `Docs/researches/groups/group-002364-21e3c301999c_research.md`

## `sources/bpf-next/drivers/net/dsa/Kconfig`
- Purpose: top-level Kconfig menu for DSA switch drivers under `drivers/net/dsa`.
- Important configuration: gates all entries on `NET_DSA`, includes subdirectories via `source`, and defines per-driver symbols such as `NET_DSA_BCM_SF2`, `NET_DSA_MT7530*`, `NET_DSA_MV88E6060`, `NET_DSA_SMSC_LAN9303*`, `NET_DSA_VITESSE_VSC73XX*`, and others.
- Dependencies/integration: many symbols `select` tag drivers, PHY helpers, regmap, MDIO helpers, or imply transport-specific backends. This file is the integration point connecting the DSA core menu to vendor-specific Kconfig fragments like `b53/Kconfig`.
- Risks/study notes: `select` vs `imply` is significant here; e.g. `NET_DSA_MT7530` implies but does not force MDIO/MMIO backends. Transport split symbols (`*_I2C`, `*_MDIO`, `*_SPI`, `*_PLATFORM`) are important for understanding which compilation units become reachable.
