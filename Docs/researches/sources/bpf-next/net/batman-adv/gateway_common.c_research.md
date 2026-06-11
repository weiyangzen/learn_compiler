# Research: sources/bpf-next/net/batman-adv/gateway_common.c

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/gateway_common.c`
- Purpose: shared gateway capability advertisement/consumption layer via TVLV, independent of the selection algorithm.
- Important symbols: `batadv_gw_tvlv_container_update()` publishes local gateway bandwidth when in server mode; `batadv_gw_tvlv_ogm_handler_v1()` parses remote GW capability and updates gateway nodes; `batadv_gw_init/free()` register/unregister the TVLV handler.
- Dependencies/integration: bridges `bat_priv->gw.mode` and bandwidth atomics to TVLV containers, and feeds parsed TVLV data into `batadv_gw_node_update()` and gateway reselection.
- Risks/study notes: zero bandwidth is treated as “not a gateway”; malformed or undersized TVLV data collapses to removal semantics rather than partial update.
