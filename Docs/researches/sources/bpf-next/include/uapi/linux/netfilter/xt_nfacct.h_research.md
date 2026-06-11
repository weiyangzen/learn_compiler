# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_nfacct.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_nfacct.h`
Purpose: xt match payload referencing nfnetlink accounting objects. Important symbols: `xt_nfacct_match_info{,_v1}` with `NFACCT_NAME_MAX`-sized name and opaque pointer; depends on `nfnetlink_acct.h`. Integration role: rules can consult named accounting objects; risks/study notes: v1 only tightens pointer alignment.
