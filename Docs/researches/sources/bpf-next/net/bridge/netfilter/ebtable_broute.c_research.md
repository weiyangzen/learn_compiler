# Research: sources/bpf-next/net/bridge/netfilter/ebtable_broute.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebtable_broute.c`
Purpose: registers the legacy `broute` table that decides whether ingress bridge-port traffic should be routed or bridged before normal bridge processing.

Important symbols/configuration: initial table contains a single `BROUTING` chain with default `EBT_ACCEPT`; `ebt_broute()` runs `ebt_do_table()`, remaps `NF_DROP` into “route instead of bridge” by setting `BR_INPUT_SKB_CB(skb)->br_netfilter_broute`, and repairs `pkt_type` in a bridge-local-address corner case.

Dependencies and integration: hooks `NF_BR_PRE_ROUTING` at `NF_BR_PRI_FIRST`; depends on bridge private skb control block and the generic legacy core for table execution/registration.

Risks: the historical “DROP means route” semantic is intentionally awkward and preserved for compatibility; packet-type fixup is subtle but necessary for correct later delivery.

Study notes: this is the clearest place where legacy ebtables semantics diverge from generic netfilter verdict intuition.
