# Research: sources/bpf-next/include/linux/pim.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/pim.h`
- Purpose: Protocol Independent Multicast header definitions and small helpers.
- Important symbols/config: version/type constants for PIMv1/v2, `PIM_NULL_REGISTER`, message type enum, wire header structs `pimhdr` and `pimreghdr`, helpers `pim_hdr()`, `pim_hdr_version()`, `pim_hdr_type()`, `pim_ipv4_all_pim_routers()`, and `ipmr_pimsm_enabled()`.
- Dependencies/integration: used by multicast routing/network stack code, with skbuff transport-header access and config checks for `CONFIG_IP_PIMSM_V1/V2`.
- Risks/study notes: header layout is wire-format sensitive; `type` packs both version and message type nibble, so helper accessors should be preferred over direct field interpretation.
