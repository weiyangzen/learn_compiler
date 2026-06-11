# Research: sources/bpf-next/include/uapi/linux/if_addr.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/if_addr.h`
Purpose: rtnetlink address-message header and attribute definitions for interface address configuration.
Important symbols: `struct ifaddrmsg`, attribute enum `IFA_*`, address flags `IFA_F_*`, `struct ifa_cacheinfo`, and protocol constants `IFAPROT_*`.
Dependencies/integration: Includes `<linux/netlink.h>`; used in RTM_NEWADDR/DELADDR/GETADDR message encoding.
Risks/study notes: The comment clarifying `IFA_ADDRESS` versus `IFA_LOCAL` on point-to-point links is essential. `IFA_FLAGS` can override the 8-bit `ifa_flags` field with a u32 attribute, so parsers must prefer the attribute when present.
