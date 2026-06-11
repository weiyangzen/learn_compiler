# Research: sources/bpf-next/include/uapi/linux/selinux_netlink.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/selinux_netlink.h`
- Purpose: SELinux netlink event/message definitions.
- Important symbols/config: message types `SELNL_MSG_*`, multicast groups/macros `SELNLGRP_*`, and payload structs `selnl_msg_setenforce` / `selnl_msg_policyload`.
- Dependencies/integration: used by userland listeners for SELinux enforcement-mode and policy-load notifications.
- Risks: tiny ABI surface, but legacy userspace group bitmasks and enum groups coexist and should not be conflated.
- Study notes: only AVC-related multicast group is exposed here.
