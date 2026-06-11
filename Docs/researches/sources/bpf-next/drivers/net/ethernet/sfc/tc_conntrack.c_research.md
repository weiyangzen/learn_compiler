# Research: sources/bpf-next/drivers/net/ethernet/sfc/tc_conntrack.c

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/tc_conntrack.c`
- Purpose: implements conntrack offload state for MAE-backed TC rules, including zone registration, exact-match parsing, NAT metadata extraction, hardware insertion/removal, and stats.
- Important symbols: two `rhashtable`s (`ct_zone_ht`, `ct_ht`), `efx_tc_ct_parse_match()` for validating supported dissector keys, `efx_tc_ct_mangle()` for NAT/SNAT/DNAT extraction, `efx_tc_ct_replace/destroy/stats()`, and zone lifecycle via `efx_tc_ct_register_zone()` / `efx_tc_ct_unregister_zone()`.
- Dependencies: uses TC flower APIs, `nf_flow_table_offload_add_cb()/del_cb()`, MAE operations (`efx_mae_insert_ct`, `efx_mae_remove_ct`), and counter helpers from `tc_counters`.
- Integration role: attaches a flowtable callback per conntrack zone so netfilter flowtable events become hardware CT entries, with one `efx_tc_ct_entry` per `tc->cookie`.
- Risks: parsing is intentionally narrow: only exact-match IPv4/IPv6 + TCP/UDP + ports + limited TCP flags + CT metadata mark. Labels, IPv6 NAT, mixed SNAT/DNAT mangles, and broader action sets are rejected. Removal depends on RCU grace periods to avoid counter use-after-free.
- Study notes: the key layout of `efx_tc_ct_entry` is significant because `efx_tc_ct_ht_params.key_len = offsetof(..., linkage)` hashes the leading fields as the object identity. Also note teardown paths distinguish init-failure destroy from normal fini.
