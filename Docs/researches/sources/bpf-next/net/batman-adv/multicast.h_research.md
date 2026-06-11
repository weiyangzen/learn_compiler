# Research: sources/bpf-next/net/batman-adv/multicast.h

Source group: `group-004028-e0d4d96debae`
Grouped report: `Docs/researches/groups/group-004028-e0d4d96debae_research.md`

## `sources/bpf-next/net/batman-adv/multicast.h`
- Purpose: exported multicast optimization interface plus compile-time stubs.
- Important symbols: `enum batadv_forw_mode` defines the policy boundary consumed by mesh TX: `BATADV_FORW_BCAST`, `BATADV_FORW_UCASTS`, `BATADV_FORW_MCAST`, `BATADV_FORW_NONE`.
- Public API under `CONFIG_BATMAN_ADV_MCAST`: mode selection, multicast fanout send path, init/free hooks, netlink info dump, originator purge cleanup, and helpers implemented in `multicast_forw.c` for tracker TVLV handling and multicast packet construction.
- Stub behavior when multicast is disabled: mode always degrades to broadcast, send helpers free/drop the skb, info dump becomes no-op or `-EOPNOTSUPP`.
- Integration role: central abstraction layer letting callers compile without `#ifdef` noise while preserving conservative fallback semantics.
- Risks/study notes: the disabled-mode stubs are behaviorally significant, especially `batadv_mcast_forw_send()` and `batadv_mcast_forw_mcsend()` consuming the skb.
