# Research: sources/bpf-next/include/uapi/linux/hsr_netlink.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/hsr_netlink.h`
Purpose: Generic-netlink attribute/command IDs for HSR/PRP node state management and notifications.
Important symbols: attribute enum `HSR_A_*` and command enum `HSR_C_*`.
Dependencies/integration: Family-specific schema used with generic netlink elsewhere.
Risks/study notes: Minimal header, but IDs are stable ABI. Separate attrs for both interface ages/sequences and dual node addresses reflect HSR/PRP redundancy state exposure.
