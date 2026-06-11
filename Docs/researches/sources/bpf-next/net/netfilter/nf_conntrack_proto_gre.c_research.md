# Research: sources/bpf-next/net/netfilter/nf_conntrack_proto_gre.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_proto_gre.c`
- Purpose: GRE conntrack support, especially PPTP-style keyed GRE, with keymap management and timeout handling.
- Important symbols/config: keymap helpers `gre_keymap_lookup()`, `nf_ct_gre_keymap_add()`, `nf_ct_gre_keymap_destroy()`, tuple parser `gre_pkt_to_tuple()`, packet handler `nf_conntrack_gre_packet()`, per-net init `nf_conntrack_gre_init_net()`.
- Dependencies/integration: depends on `struct nf_ct_pptp_master` to store per-master keymap pointers, uses an RCU list plus `keymap_lock`, and exposes `nf_conntrack_l4proto_gre` for the generic conntrack core.
- Risks/study notes: non-PPTP/unsupported GRE falls back to zeroed keys, behaving more like generic matching. Only GRE version 1 with `GRE_PROTO_PPP` is handled specially. Keymap lifetime spans RCU list removal plus `kfree_rcu`, so lookup/add/destroy ordering matters.
