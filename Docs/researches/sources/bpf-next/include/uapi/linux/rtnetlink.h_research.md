# Research: sources/bpf-next/include/uapi/linux/rtnetlink.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/rtnetlink.h`
- Purpose: central netlink ABI for routing, link, address, neighbour, tc, nexthop, tunnel, and multicast event messaging.
- Important symbols/config: huge `RTM_*` message enum, attribute container `struct rtattr` and `RTA_*` macros, routing objects (`rtmsg`, `rtnexthop`, `rta_cacheinfo`, `ifinfomsg`, `tcmsg`), group enums `RTNLGRP_*`, and many attribute enums (`RTA_*`, `TCA_*`, etc.).
- Dependencies/integration: builds on `netlink.h`, `if_link.h`, `if_addr.h`, `neighbour.h`; this is the ABI consumed by `iproute2`-style tooling.
- ABI details: every nested family uses length/alignment macros; several old userspace multicast constants remain under `#ifndef __KERNEL__` for compatibility.
- Risks: extremely dense ABI surface with many extensible enums; parsers must honor alignment and unknown-attribute skipping. Some fields are overloaded (`tcm_parent` / `tcm_block_index`).
- Study notes: learn the repeated pattern: netlink header -> family-specific fixed header -> aligned `rtattr` stream.
