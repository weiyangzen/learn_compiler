# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_SYNPROXY.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_SYNPROXY.h`
Purpose: thin alias layer from xtables to generic `nf_synproxy` definitions. Important symbols: `XT_SYNPROXY_OPT_*` aliases and `#define xt_synproxy_info nf_synproxy_info`. Integration role: avoids duplicating ABI between nft and xt synproxy paths; risks/study notes: actual structure lives elsewhere.
