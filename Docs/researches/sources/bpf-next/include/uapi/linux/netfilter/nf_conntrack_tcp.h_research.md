# Research: sources/bpf-next/include/uapi/linux/netfilter/nf_conntrack_tcp.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nf_conntrack_tcp.h`
- Purpose: Exposes TCP conntrack states and per-direction TCP feature/state flags.
- Important symbols/deps: `enum tcp_conntrack`, flag macros like `IP_CT_TCP_FLAG_WINDOW_SCALE`, `...SACK_PERM`, `...DATA_UNACKNOWLEDGED`, and `struct nf_ct_tcp_flags`.
- Integration/risk/study notes: Contains both externally visible states and internal-ish timeout-related sentinel values; `TCP_CONNTRACK_LISTEN` is obsolete and aliased to `SYN_SENT2`, showing ABI preservation pressure.
