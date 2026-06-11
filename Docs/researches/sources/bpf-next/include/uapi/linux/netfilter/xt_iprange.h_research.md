# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_iprange.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_iprange.h`
Purpose: source/destination address-range match payload. Important symbols: flag bits `IPRANGE_SRC/DST/...`, `xt_iprange_mtinfo` with `nf_inet_addr` min/max pairs. Integration role: matches IPv4 or IPv6 addresses by inclusive range; risks/study notes: flags choose which endpoints are active and whether to negate.
