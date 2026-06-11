# Research: sources/bpf-next/drivers/net/ethernet/faraday/Kconfig

Source group: `group-002448-69575bfadf47`
Grouped report: `Docs/researches/groups/group-002448-69575bfadf47_research.md`

## `sources/bpf-next/drivers/net/ethernet/faraday/Kconfig`
- Purpose: Kconfig menu for Faraday Ethernet drivers.
- Important configuration: vendor umbrella `NET_VENDOR_FARADAY`; two drivers are exposed, `FTMAC100` and `FTGMAC100`. Both are blocked on 64-bit with `BROKEN`, and `FTGMAC100` selects `PHYLIB`, `FIXED_PHY`, optional `MDIO_ASPEED`, and `CRC32`.
- Integration role: controls compilation of Faraday 10/100 and gigabit MAC drivers.
- Study notes: the explicit `BROKEN` dependency on 64-bit is a visible portability warning for both Faraday drivers in this subset.
