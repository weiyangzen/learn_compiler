# Research: sources/bpf-next/include/uapi/linux/if_bonding.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/if_bonding.h`
Purpose: Bonding-driver userspace ABI for configuration, status queries, and 802.3ad stats/constants.
Important symbols: bond mode constants, link/state constants, hashing policies, `ifbond`, `ifslave`, `ad_info`, old ioctl numbers `BOND_*_OLD`, and nested xstats enums.
Dependencies/integration: Includes `if.h`, `types.h`, and `if_ether.h`; used by legacy `ifenslave`-style tooling and netlink/xstats consumers.
Risks/study notes: Mixes obsolete ioctl API with newer stats definitions, reflecting long compatibility history. `BOND_ABI_VERSION` is the key visible compatibility marker.
