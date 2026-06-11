# Research: sources/bpf-next/include/linux/if_link.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_link.h`
- Purpose: kernel-private additions to `uapi/linux/if_link.h`, specifically VF info/stats structures not meant for userspace exposure.
- Important symbols: `struct ifla_vf_stats`, `struct ifla_vf_info`.
- Dependencies/integration: extends rtnetlink/VF control plumbing while hiding kernel-only layout from UAPI consumers.
- Risks: although adjacent to UAPI, this header explicitly says these structs are not userspace ABI; changes here affect only kernel-side netlink handling.
- Study notes: mostly inventory data for SR-IOV/virtual-function management.
