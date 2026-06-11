# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_owner.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_owner.h`
Purpose: owner match ABI for UID/GID/socket state. Important symbols: `XT_OWNER_*` bits and `xt_owner_match_info` ranges plus `match`/`invert` masks. Integration role: filters locally generated packets by process ownership or socket presence; risks/study notes: only meaningful in local-output contexts.
