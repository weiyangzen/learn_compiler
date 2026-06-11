# Research: sources/bpf-next/drivers/net/ieee802154/mcr20a.c

Source group: `group-002683-4b61182fb545`
Grouped report: `Docs/researches/groups/group-002683-4b61182fb545_research.md`

## `sources/bpf-next/drivers/net/ieee802154/mcr20a.c`
- Purpose: SPI/regmap-based driver for the NXP MCR20A, with asynchronous IRQ/state-machine handling for TX, RX, CCA, filtering, and PHY configuration.
- Important symbols/config: `struct mcr20a_local` prebuilds multiple SPI messages for TX/RX/IRQ paths; `mcr20a_dar_regmap` and `mcr20a_iar_regmap` model direct vs. indirect register spaces; `mcr20a_phy_init()` and `mcr20a_hw_setup()` contain most hardware policy.
- Dependencies/integration: Uses SPI, regmap, GPIO reset, IRQ, `ieee802154_ops`, and register definitions from `mcr20a.h`; supports channel, TX power, CCA mode/ED level, address filtering, and promiscuous mode via Linux PHY APIs.
- Risks/study notes: Driver flow is callback-heavy and sequence-sensitive (`SEQIRQ`, RX/TX completion, IRQ clearing, re-enter RX); much of bring-up is magic-value programming from silicon docs; async regmap/SPI mixing means ordering bugs are a plausible failure mode.
