# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-ethtool.c

Source group: `group-002628-ed28241e9a5a`
Grouped report: `Docs/researches/groups/group-002628-ed28241e9a5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-ethtool.c`
- Purpose: ethtool operations for Qualcomm EMAC: stats, pause config, ring sizes, register dump, logging level, and one private flag.
- Important symbols: stat name table `emac_ethtool_stat_strings`, `EMAC_STATS_LEN`, register snapshot list `emac_regs[]`, private flag `EMAC_PRIV_ENABLE_SINGLE_PAUSE`, and exported `emac_set_ethtool_ops()`.
- Dependencies: uses `struct emac_adapter` fields from `emac.h`, PHY helpers from `<linux/phy.h>`, and standard ethtool APIs. Reinit paths call `emac_reinit_locked()` when settings affect live hardware.
- Integration role: user-space tuning/inspection hook for the EMAC driver; it exposes runtime knobs that map directly to adapter state consumed by `emac-mac.c`.
- Risks: `emac_get_ethtool_stats()` does `memcpy(data, &adpt->stats, EMAC_STATS_LEN * sizeof(u64))`, so it assumes the first part of `adpt->stats` is a contiguous `u64` array matching `emac_ethtool_stat_strings`; any future struct layout drift would silently corrupt the stat mapping.
- Study notes: the only private flag toggles the single-pause-frame workaround described in MAC code comments; ringparam setters clamp within hardware min/max and force a full reinit if the interface is up.
