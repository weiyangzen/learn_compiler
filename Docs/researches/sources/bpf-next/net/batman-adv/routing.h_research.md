# Research: sources/bpf-next/net/batman-adv/routing.h

Source group: `group-004029-9464dcd0383e`
Grouped report: `Docs/researches/groups/group-004029-9464dcd0383e_research.md`

## `sources/bpf-next/net/batman-adv/routing.h`
- Purpose: public routing/receive API for batman-adv packet classes plus route-update and router-selection helpers.
- Important symbols: exported receive entry points for ICMP, unicast, fragments, broadcast, unicast TVLV, unhandled unicast, multicast; `batadv_update_route()`, `batadv_find_router()`, and `batadv_window_protected()`.
- Dependencies/config: includes `main.h`; `CONFIG_BATMAN_ADV_MCAST` controls whether multicast receive is real or an inline drop stub.
- Integration role: central header consumed by send/originator/packet-dispatch code paths.
- Risks/study notes: the multicast stub frees the skb and returns `NET_RX_DROP`, so callers must treat the API as consuming the buffer in all configurations.
