# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_policy.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_policy.h`
Purpose: IPsec/XFRM policy match ABI. Important symbols: `XT_POLICY_MAX_ELEM`, mode/flag enums, `xt_policy_spec`, `xt_policy_elem`, `xt_policy_info`; depends on `nf_inet_addr`/`in_addr`/`in6_addr`. Integration role: matches one or more transformed tunnel/transport policy elements; risks/study notes: kernel/userspace union layout differs by address type wrapper, so only UAPI structs should be used directly.
