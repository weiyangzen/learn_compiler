# Research: sources/bpf-next/drivers/net/ethernet/sun/sunhme.c

Source group: `group-002662-d4a599285c78`
Grouped report: `Docs/researches/groups/group-002662-d4a599285c78_research.md`

## `sources/bpf-next/drivers/net/ethernet/sun/sunhme.c`
- Full HME/BigMac driver implementation for SBUS and PCI, covering probe/remove, PHY access, autonegotiation, DMA ring setup, interrupt handling, TX/RX paths, multicast programming, and ethtool support.
- Key abstractions: bus-dependent accessors (`hme_write32`, `hme_write_rxd`, `hme_read_desc32`), MII bit-bang/frame-mode helpers (`happy_meal_bb_*`, `happy_meal_tcvr_*`), timer-driven link state machine (`arbwait`, `lupwait`, `ltrywait`), and lifecycle functions `happy_meal_init/open/close/start_xmit/interrupt`.
- Dependencies: `sunhme.h`, Linux netdev/DMA/MII/ethtool/timer APIs, PCI and OF/platform plumbing, plus SBUS-specific register access on SPARC builds.
- Integration role: this is the operational driver for `sunhme.h` hardware definitions. It also handles Quattro/QFE aggregation on both SBUS and PCI and exports the module entry points.
- Concrete risks visible here: `unmap_partial_tx_skb()` never advances `first_entry`, so the cleanup loop can spin forever on DMA-map failure; `hme_get_link()` refreshes `sw_bmcr` but returns `sw_bmsr`, so link reporting can be stale; the driver is heavily quirk-driven and resets hardware aggressively on many error bits, which is correct for brittle hardware but makes fault paths important study targets.
