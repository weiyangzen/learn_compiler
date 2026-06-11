# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ethtool.c

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ethtool.c`
- Purpose: full ethtool implementation for Atlantic: regs, stats, driver info, RSS, RX flow steering, coalescing, WOL, EEE, pause params, ring sizing, PTP timestamp info, module EEPROM, private flags, and MACsec/PTP-aware stat reporting.
- Important symbols: `aq_ethtool_ops`; stat-name tables; `aq_ethtool_n_stats()` and `aq_ethtool_get_strings()` dynamically size and label stats based on traffic classes, PTP rings, and MACsec state; setters route into `aq_nic_*`, `aq_hw_ops`, `aq_fw_ops`, `aq_filters_*`, and `aq_macsec_*`.
- Dependencies/integration: this is the user-facing control surface hung off `ndev->ethtool_ops` in `aq_main.c`. It depends heavily on `aq_nic` abstractions plus optional `aq_ptp`, `aq_filters`, and `aq_macsec`.
- Risks: `get_drvinfo()` sets `drvinfo->regdump_len = regs_count` while `get_regs_len()` returns `regs_count * sizeof(u32)`, so byte-count consistency is questionable; `aq_ethtool_set_rss()` copies indirection entries without visible validation against queue count; some restart paths (`set_priv_flags`, `set_ringparam`) close/open or reallocate live resources and rely on downstream error handling.
