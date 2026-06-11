# Research: sources/bpf-next/net/batman-adv/gateway_client.h

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/gateway_client.h`
- Purpose: gateway-client public API and inline refcount release helper.
- Important symbols: election/status APIs, gateway list mutation APIs, `batadv_gw_dump`, DHCP helpers, selected-gateway getters, and inline `batadv_gw_node_put()`.
- Dependencies/integration: consumers include this to interact with GW client/server state without knowing list internals.
- Risks/study notes: ownership is explicit; any getter returning a `gw_node` or `orig_node` reference must be paired with the corresponding `put`.
