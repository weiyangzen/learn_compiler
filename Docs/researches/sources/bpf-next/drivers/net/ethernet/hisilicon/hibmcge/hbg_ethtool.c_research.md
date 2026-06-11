# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_ethtool.c

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_ethtool.c`
- Purpose: ethtool operations, stats export, register dump, pause configuration, RMON/MAC/control stats, and software accumulation of hardware counters.
- Important symbols: `hbg_ethtool_stats_info[]` and companion arrays define exported metrics and backing registers; `hbg_update_stats()` bulk-accumulates register counters into `priv->stats`; `hbg_ethtool_reset()` delegates dedicated reset to `hbg_reset()`.
- Dependencies/integration: depends on `hbg_hw` register access, PHY ethtool helpers, and offset macros from `hbg_ethtool.h`; `hbg_main.c` installs the ops.
- Risks/study notes: stats are additive via `HBG_STATS_U`, so callers must avoid double-counting frequency mistakes; many counters are “dump-and-add” 32-bit hardware registers, explaining the periodic 30-second service refresh in `hbg_main.c`; register dump type/base separation is part of the user-visible ethtool ABI.
