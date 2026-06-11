# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_rpc.c

Source group: `group-002586-cac561405554`
Grouped report: `Docs/researches/groups/group-002586-cac561405554_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_rpc.c`
- Purpose: programs RSS tables/keys, action TCAM, MACDA/IP TCAMs, BMC coexistence rules, and sync helpers for host/BMC MAC/IP filters.
- Important symbols/config: `fbnic_rss_reinit()` builds host/xcast RSS rules and optional timestamp destinations; `fbnic_bmc_rpc_init()` reserves MACDA/action entries for BMC addresses; `__fbnic_uc_sync/__fbnic_mc_sync/__fbnic_ip4_sync/__fbnic_ip6_sync()` allocate/update TCAM slots while preserving ordering constraints.
- Dependencies/integration: called from netdev RX-mode changes, open path, service task, and crash recovery; uses firmware capability bits such as `fw_cap.all_multi`, `need_bmc_tcam_reinit`, and `need_bmc_macda_sync`.
- Risks/study notes: this file encodes subtle packing/priority rules: shared MACDA space between host and BMC, reverse/forward TCE TCAM rewrite modes, and IPv4/IPv6 prefix ordering logic using inverted masks. These are high-risk areas for silent filtering regressions.
