# Research: sources/bpf-next/include/uapi/linux/netfilter/nf_nat.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nf_nat.h`
- Purpose: Userspace NAT range/type definitions shared by netfilter NAT configuration paths.
- Important symbols/deps: Range flag macros `NF_NAT_RANGE_*`, IPv4-only compat structs `nf_nat_ipv4_range` / `nf_nat_ipv4_multi_range_compat`, generic `nf_nat_range`, and extended `nf_nat_range2`.
- Integration/risk/study notes: This header shows ABI evolution from IPv4-only to family-agnostic address unions and later `base_proto` support; callers must pick the correct range struct for the interface they target.
