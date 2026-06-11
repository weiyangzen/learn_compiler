# Research: sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-ethtool.c

Source group: `group-002664-3750faa6247f`
Grouped report: `Docs/researches/groups/group-002664-3750faa6247f_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-ethtool.c`
- Purpose: ethtool implementation for AM65 CPSW slave netdevs, covering runtime PM wrapping, register dumps, queue/channel settings, stats exposure, link settings via phylink, timestamping, private flags, coalescing, and MAC Merge/IET controls.
- Important symbols: register-dump descriptors `am65_cpsw_regdump_hdr`, `am65_cpsw_regdump_item`, `am65_cpsw_regdump`; stats layout `am65_cpsw_stats_regs`, `am65_host_stats`, `am65_slave_stats`; MM helpers `am65_cpsw_get_mm`, `am65_cpsw_set_mm`, `am65_cpsw_get_mm_stats`; exported ops table `am65_cpsw_ethtool_ops_slave`.
- Dependencies/integration: depends on `am65-cpsw-nuss.h`, `am65-cpsw-qos.h`, `cpsw_ale.h`, `am65-cpts.h`, phylink, and runtime PM; it reads hardware stats from host/port stat blocks, delegates link/WOL/EEE/pause operations to phylink, and only exposes CPTS/MM features when their configs are enabled.
- Risks: the regdump comments describe `len` as “in u32”, but the formulas and `get_regs_len()` usage are byte-oriented; in `am65_cpsw_get_regs()`, the ALE-table case advances `pos` by a byte count even though `pos` indexes `u32` entries, which is worth auditing; live reconfiguration is intentionally restricted by `usage_count` and QoS conflicts.
- Study notes: this file is mostly policy glue rather than datapath logic; the most important areas are the stats/register schemas, the per-queue coalescing interface, and the MM/FPE controls that touch both ethtool and QoS state.
