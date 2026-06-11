# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/core.h

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/core.h`
Purpose: shared driver state and helper definitions for the EMAC core and companion blocks.

- Important symbols: `struct emac_instance` is the central per-netdev state object. `struct emac_stats` and `struct emac_error_stats` back ethtool/legacy counters. Inline helpers `emac_rx_size`, `emac_rx_skb_size`, `emac_rx_sync_size`, `emac_has_feature`, `emac_xaht_base`, `emac_gaht_base` capture buffer sizing and hash-table layout.
- Configuration: `NUM_TX_BUFF`/`NUM_RX_BUFF` come from `CONFIG_IBM_EMAC_TXB/RXB`; feature flags such as `EMAC_FTR_EMAC4`, `EMAC_FTR_HAS_TAH`, `EMAC_FTR_460EX_PHY_CLK_FIX`, `EMAC_APM821XX_REQ_JUMBO_FRAME_SIZE` define SoC-specific behavior.
- Dependencies: includes `emac.h`, `phy.h`, `zmii.h`, `rgmii.h`, `mal.h`, `tah.h`, `debug.h`; this header is the glue layer tying all EMAC submodules together.
- Integration role: all source files manipulating EMAC instances depend on this layout being stable. XAHT/GAHT macros parameterize multicast hash register layout across EMAC4 and EMAC4SYNC variants.
- Risks: stats layout must stay synchronized with the string table in `core.c`; feature-mask logic mixes compile-time possible bits with runtime detected bits, so silent config mismatches are possible. Descriptor counts are capped at 256 with a preprocessor error.
- Study notes: `struct emac_instance` tells you almost everything the driver manages: platform-device dependencies, PHY/link work, optional bridges, descriptor rings, skb arrays, stats, and synchronization primitives.
