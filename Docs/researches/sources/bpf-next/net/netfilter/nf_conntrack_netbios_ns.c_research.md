# Research: sources/bpf-next/net/netfilter/nf_conntrack_netbios_ns.c

Source group: `group-004108-673b06336b20`
Grouped report: `Docs/researches/groups/group-004108-673b06336b20_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_netbios_ns.c`
- Purpose: minimal helper for NetBIOS name-service broadcast traffic that relies on generic broadcast conntrack behavior.
- Important symbols/config: module param `timeout`; `exp_policy` with `.max_expected = 1`; helper callback `netbios_ns_help`; registered helper object `helper`.
- Dependencies: generic conntrack helper registration and `nf_conntrack_broadcast_help`.
- Integration role: binds to IPv4 UDP/137 (`NMBD_PORT`) and creates expectations for replies to locally-originating NetBIOS name service broadcasts.
- Risks: almost all behavior is delegated, so correctness depends on `nf_conntrack_broadcast_help`; timeout is copied into `exp_policy.timeout` at init and there is no runtime re-sync after registration.
- Study notes: this file is a good reference for the smallest viable helper: static policy, trivial `help` wrapper, single helper registration/unregistration.
