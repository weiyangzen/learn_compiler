# Research: sources/bpf-next/tools/include/uapi/linux/if_addr.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/if_addr.h`
Purpose: netlink UAPI for interface address objects. Important symbols are `struct ifaddrmsg`, address attribute enums (`IFA_*`), address-state flags (`IFA_F_*`), `struct ifa_cacheinfo`, and compatibility helpers `IFA_RTA`/`IFA_PAYLOAD`; dependencies are `linux/types.h` and `linux/netlink.h`. Integration role: used in rtnetlink address add/delete/dump messages, with `IFA_FLAGS` extending the legacy 8-bit `ifa_flags`. Risks/study notes: the comment on `IFA_ADDRESS` vs `IFA_LOCAL` is operationally important, especially for point-to-point interfaces.
