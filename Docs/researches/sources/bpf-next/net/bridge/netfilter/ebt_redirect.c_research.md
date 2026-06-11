# Research: sources/bpf-next/net/bridge/netfilter/ebt_redirect.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_redirect.c`
Purpose: ebtables target that redirects a bridged frame to the local bridge/port MAC by rewriting destination MAC and marking the skb as host-bound.

Important symbols/configuration: `ebt_redirect_tg()` rewrites `h_dest` to the bridge device MAC in prerouting or the ingress device MAC in brouting, then sets `PACKET_HOST`; `ebt_redirect_tg_check()` limits use to `"nat"` prerouting or `"broute"` brouting.

Dependencies and integration: uses `br_port_get_rcu()` to resolve bridge master from ingress port; registered as xtables target `"redirect"`.

Risks: hook-sensitive semantics are important; calling in the wrong place could redirect to the wrong MAC; rewriting to host traffic changes later delivery path significantly.

Study notes: conceptually similar to DNAT, but destination is derived from the current bridge/port rather than supplied by rule data.
