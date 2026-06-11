# Research: sources/bpf-next/include/uapi/linux/netfilter/nf_synproxy.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nf_synproxy.h`
- Purpose: SYNPROXY option bits and compact configuration struct.
- Important symbols/deps: `NF_SYNPROXY_OPT_*`, mask macro, and `struct nf_synproxy_info` containing option bits, window scale, and MSS.
- Integration/risk/study notes: Small protocol-tuning ABI; note that `NF_SYNPROXY_OPT_ECN` exists but is not included in `NF_SYNPROXY_OPT_MASK`, which is an intentional detail worth checking in consumers.
