# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_ethtool.c

Source group: `group-002510-8e70944d26b0`
Grouped report: `Docs/researches/groups/group-002510-8e70944d26b0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_ethtool.c`
- Purpose: implements `ethtool_ops` for IDPF netdevices: flow steering (`rxnfc`), RSS hash/LUT management, channel/ring sizing, stats export, interrupt coalescing, link settings, and timestamp capability reporting.
- Important symbols: `idpf_add_flow_steer`/`idpf_del_flow_steer` translate ethtool flow specs into `virtchnl2_flow_rule_add_del`; `idpf_get_rxfh`/`idpf_set_rxfh` expose cached RSS state; `idpf_set_channels` and `idpf_set_ringparam` persist requested queue/descriptor settings then trigger `idpf_initiate_soft_reset`; `idpf_get_ethtool_stats` builds a constant-size stats view across port and per-queue counters.
- Dependencies/integration: tightly coupled to `idpf_vport`, `idpf_vport_config->user_config`, `virtchnl2` flow-rule/action structures, PTP support, and queue/vector state initialized in the main lib path. Most mutations run under `idpf_vport_ctrl_lock`; per-filter lists use `flow_steer_list_lock`; stats use `u64_stats_fetch_*`.
- Risks/study notes: flow steering visibly supports only `UDP_V4_FLOW` and `TCP_V4_FLOW`; capacity check uses `>` instead of `>=`, which looks like an off-by-one admission bug; `idpf_set_rxfh` copies the indirection table without visible per-entry queue validation despite the comment; `idpf_set_per_q_coalesce` indexes `q_coalesce[q_num]` without a local bounds check.
