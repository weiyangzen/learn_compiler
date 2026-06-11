# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_proto_gre.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_proto_gre.h`
- Purpose: declares GRE conntrack timeout config and tuple-to-key mapping support.
- Key symbols: `nf_ct_gre`, `nf_ct_gre_keymap`, `nf_ct_gre_keymap_add()`, `nf_ct_gre_keymap_destroy()`, `gre_pkt_to_tuple()`.
- Dependencies/integration: used by PPTP and GRE conntrack code to correlate original/reply tuples and parse GRE keys from `sk_buff`.
- Risks/study notes: keymap lifetime is RCU/list-based, so callers must respect teardown ordering and tuple ownership.
