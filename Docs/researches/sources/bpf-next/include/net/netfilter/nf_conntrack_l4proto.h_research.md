# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_l4proto.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_l4proto.h`
Purpose: abstract interface for per-L4-protocol conntrack implementations. Important symbols are `struct nf_conntrack_l4proto`, protocol-specific tuple/error/packet handlers, per-net init helpers, lookup `nf_ct_l4proto_find()`, netlink tuple helpers, invalid-packet logging helpers, and some convenience per-net accessors. Dependencies are netlink, conntrack core, and protocol-specific per-net state types; integration role is the plugin contract used by conntrack core for TCP/UDP/ICMP/SCTP/GRE/etc. Risks/study notes: the struct mixes packet processing, netlink serialization, timeout objects, and procfs printing; some helpers are only valid after protocol checks, e.g. TCP-specific state accessors.
