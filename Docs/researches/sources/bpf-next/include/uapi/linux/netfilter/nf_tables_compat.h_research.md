# Research: sources/bpf-next/include/uapi/linux/netfilter/nf_tables_compat.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nf_tables_compat.h`
Purpose: UAPI for nftables compatibility wrappers around xtables targets/matches. Important symbols: `NFTA_TARGET_*`, `NFTA_MATCH_*`, `NFTA_COMPAT_*`, `NFT_COMPAT_NAME_MAX`, `NFNL_MSG_COMPAT_GET`; dependency is nfnetlink subsystem `NFNL_SUBSYS_NFT_COMPAT`. Integration role: identifies legacy xt extension metadata carried through nft compat expressions; risks/study notes: fixed name/revision layout is ABI-sensitive and intentionally minimal.
