# Research: sources/bpf-next/include/uapi/linux/ipv6_route.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/ipv6_route.h`
Purpose: UAPI for legacy IPv6 route message structure and route flags. Important symbols: `RTF_*` route bits, `RTF_PREF(pref)` encoding, `struct in6_rtmsg`, route message event IDs, and priority defaults `IP6_RT_PRIO_USER/ADDRCONF`. Dependencies/integration: depends on `<linux/in6.h>`; used by route-management interfaces that still consume `in6_rtmsg`. Risks/study notes: includes deprecated flags and an `unsigned long rtmsg_info` field that is ABI-width-sensitive across user/kernel builds, worth checking in compat paths.
