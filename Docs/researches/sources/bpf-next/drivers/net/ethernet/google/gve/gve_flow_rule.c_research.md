# Research: sources/bpf-next/drivers/net/ethernet/google/gve/gve_flow_rule.c

Source group: `group-002460-e8b2f7e59255`
Grouped report: `Docs/researches/groups/group-002460-e8b2f7e59255_research.md`

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_flow_rule.c`
- Purpose: translate between ethtool RX classifier flow specs and gve adminq flow-rule structures, plus cached lookup helpers.
- Important symbols: `gve_fill_ethtool_flow_spec` maps queried adminq rules back to `ethtool_rx_flow_spec`; `gve_generate_flow_rule` performs the inverse; public helpers are `gve_get_flow_rule_entry`, `gve_get_flow_rule_ids`, `gve_add_flow_rule`, `gve_del_flow_rule`.
- Dependencies: tightly coupled to adminq structs/enums from `gve_adminq.h` and ethtool flow-type constants; cache state lives in `priv->flow_rules_cache`.
- Integration role: ethtool `get_rxnfc` / `set_rxnfc` handlers call into this file; cache sync behavior avoids full rereads unless requested location is outside the cached window.
- Risks: several field mappings are subtle and protocol-specific; the AH/ESP IPv6 generation path uses `usr_ip6_spec` for addresses and appears to assign `rule->key.spi` twice without writing `mask.spi`, which is a high-value line to inspect in a wider review.
- Study notes: driver rejects drop actions (`RX_CLS_FLOW_DISC`) and queue IDs beyond configured RX queues; only parsed protocol-specific flows are supported.
