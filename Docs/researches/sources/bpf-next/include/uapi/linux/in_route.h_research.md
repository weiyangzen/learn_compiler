# Research: sources/bpf-next/include/uapi/linux/in_route.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/in_route.h`
- Purpose: IPv4 route/cache flag aliases and helpers.
- Important symbols: `RTCF_*` flags, `RTCF_NAT`, `RT_TOS(tos)`.
- Dependencies/integration: assumes `RTNH_F_*`, `RTM_F_NOPMTUDISC`, and `IPTOS_TOS_MASK` are provided by includers.
- Risks: this header is thin and partially obsolete; some flags are marked unused/deprecated. Inclusion order matters because dependent macros are not declared here.
- Study notes: mostly compatibility glue between older IPv4 routing code and newer rtnetlink flag naming.
