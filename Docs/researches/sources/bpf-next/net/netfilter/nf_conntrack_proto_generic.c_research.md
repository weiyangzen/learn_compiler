# Research: sources/bpf-next/net/netfilter/nf_conntrack_proto_generic.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_proto_generic.c`
- Purpose: generic fallback L4 protocol definition plus optional netlink timeout serialization for protocols without specialized trackers.
- Important symbols/config: default timeout `nf_ct_generic_timeout = 600*HZ`, per-net initializer `nf_conntrack_generic_init_net()`, and `nf_conntrack_l4proto_generic` with `.allow_clash = true`.
- Dependencies/integration: plugs into `nf_ct_l4proto_find()` as the default protocol object. Under `CONFIG_NF_CONNTRACK_TIMEOUT`, exposes `CTA_TIMEOUT_GENERIC_*` translation helpers.
- Risks/study notes: there is no packet-state machine here; generic tracking behavior is mostly “existence + timeout”. Worth reading as the minimal shape of an `nf_conntrack_l4proto`.
