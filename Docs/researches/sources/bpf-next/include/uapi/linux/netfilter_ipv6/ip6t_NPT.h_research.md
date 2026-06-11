# Research: sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_NPT.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_NPT.h`
Purpose: IPv6 NPTv6 target payload. Important symbols: `ip6t_npt_tginfo` with source/dest prefixes, lengths, checksum adjustment. Integration role: configures stateless prefix translation; risks/study notes: `adjustment` is kernel-maintained but visible in ABI layout.
