# Research: sources/bpf-next/include/uapi/linux/netfilter/nf_log.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nf_log.h`
- Purpose: Netfilter logging option flags and prefix-size limit.
- Important symbols/deps: `NF_LOG_TCPSEQ`, `NF_LOG_TCPOPT`, `NF_LOG_IPOPT`, `NF_LOG_UID`, `NF_LOG_MACDECODE`, `NF_LOG_MASK`, `NF_LOG_PREFIXLEN`.
- Integration/risk/study notes: Small but important for xt_LOG/NFLOG-adjacent configuration; `NF_LOG_NFLOG` is reserved/unsupported and explicitly should not be reused.
