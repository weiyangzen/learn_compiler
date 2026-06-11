# Research: sources/bpf-next/include/net/netfilter/ipv4/nf_conntrack_ipv4.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/ipv4/nf_conntrack_ipv4.h`
Purpose: exports IPv4 conntrack L4 protocol handlers. Important symbols are extern `nf_conntrack_l4proto_*` instances for TCP/UDP/ICMP and optional SCTP/GRE. Integration role is registration/lookup linkage for conntrack core. Study note: this is declaration-only; feature availability follows config flags.
