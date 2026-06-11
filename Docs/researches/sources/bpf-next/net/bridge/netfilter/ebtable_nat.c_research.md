# Research: sources/bpf-next/net/bridge/netfilter/ebtable_nat.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebtable_nat.c`
Purpose: registers the legacy ebtables `nat` table with `PREROUTING`, `OUTPUT`, and `POSTROUTING` base chains.

Important symbols/configuration: `NAT_VALID_HOOKS` covers bridge pre/local-out/post; `ebt_ops_nat[]` binds `ebt_do_table` at bridge NAT priorities for dst-before-routing and src-postrouting behavior.

Dependencies and integration: same template/per-net registration pattern as other legacy tables; target modules such as `snat`, `dnat`, `redirect`, `arpreply` depend on this table existing for their intended placements.

Risks: hook priority mistakes here would change L2 NAT timing; otherwise the file is straightforward registration code.

Study notes: compare directly with `ebtable_filter.c` and `ebtable_broute.c`; the table definition pattern is identical, only hooks/priorities differ.
