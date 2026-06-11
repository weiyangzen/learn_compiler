# Research: sources/bpf-next/drivers/net/ethernet/freescale/ucc_geth_ethtool.c

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/ucc_geth_ethtool.c`
- Purpose: ethtool surface for the UCC GETH driver, covering link settings, pause params, message level, register dump, ring sizes, statistics, and WoL.
- Important symbols/config: `uec_ethtool_ops`; phylink passthrough helpers (`phylink_ethtool_*`); `uec_get_ringparam()/uec_set_ringparam()` only act on queue 0; stats string tables are split into hardware, TX firmware, and RX firmware buckets based on `ug_info->statisticsMode`.
- Dependencies/integration: uses `ucc_geth_private` / `ucc_geth_info` from `ucc_geth.h`, phylink for negotiated settings/WoL, and raw MMIO/PRAM reads for stats exposure.
- Risks/study notes: the file itself documents “first queue only”; `uec_set_ringparam()` can accept non-power-of-two ring sizes that the core driver indexes with bitmasks; hardware stats export reads a flat `u32` window from `&ug_regs->tx64`, so string count/layout must stay perfectly aligned with `struct ucc_geth`.
