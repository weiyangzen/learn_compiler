# Research: sources/bpf-next/drivers/net/ethernet/altera/altera_tse_ethtool.c

Source group: `group-002384-a3ecf44b51a7`
Grouped report: `Docs/researches/groups/group-002384-a3ecf44b51a7_research.md`

## `sources/bpf-next/drivers/net/ethernet/altera/altera_tse_ethtool.c`
- Purpose: exposes TSE driver information, register dumps, stats, message level control, and link settings through ethtool.
- Important symbols: `stat_gstrings`, `tse_fill_stats()`, `tse_get_regs()`, `tse_ethtool_{get,set}_link_ksettings()`, and `tse_ethtool_ops`.
- Dependencies: `altera_tse.h` MMIO helpers, Linux ethtool API, and phylink’s ethtool bridge (`phylink_ethtool_ksettings_*`).
- Integration role: `altera_tse_set_ethtool_ops()` is called from probe, so user space gets stats and register visibility without touching core TX/RX logic.
- Risks: 64-bit counters are assembled from separate MSB/LSB reads without a latch, so values can be inconsistent under traffic; `tse_get_regs()` blindly dumps the first 128 32-bit registers even though some TSE register regions are optional/reserved.
- Study notes: the stat names map directly onto `struct altera_tse_mac` counters; useful for understanding which hardware counters the driver trusts versus which kernel `net_device_stats` fields it updates in software.
