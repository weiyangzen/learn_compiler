# Research: sources/bpf-next/net/batman-adv/gateway_client.c

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/gateway_client.c`
- Purpose: manages gateway-client state: selected gateway tracking, gateway list mutation, reselection/election, DHCP recipient parsing, and “current best gateway” checks.
- Important symbols/config: refcounted gateway objects (`batadv_gw_node_release`, `batadv_gw_node_get`, `batadv_gw_node_put` in header), selection helpers (`batadv_gw_get_selected_gw_node/orig`, `batadv_gw_select`, `batadv_gw_reselect`, `batadv_gw_election`, `batadv_gw_check_election`), list maintenance (`batadv_gw_node_add/update/delete/free`), `batadv_gw_dhcp_recipient_get`, and `batadv_gw_out_of_range`.
- Dependencies/integration: depends on `algo_ops->gw` callbacks, originator/router/neigh state, translation table lookup, uevent emission, and gateway TVLV data from `gateway_common.c`.
- Risks: selection is distributed across algorithm callbacks and mutable RCU state; `batadv_gw_out_of_range()` is heuristic and only meaningful for DHCP-to-server unicast traffic; incorrect DHCP header parsing would misclassify packets, though the checks are conservative.
- Study notes: the observable state machine is “gateway announced via TVLV -> list updated -> client reselection flag set -> election chooses/changes current gateway -> uevent emitted”.
