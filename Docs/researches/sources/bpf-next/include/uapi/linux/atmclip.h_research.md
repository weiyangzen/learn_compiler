# Research: sources/bpf-next/include/uapi/linux/atmclip.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atmclip.h`
- Purpose: minimal Classical IP over ATM constants and interface-creation ioctl.
- Important symbols/configuration: LLC header length, default MTU, idle timer/check interval, `SIOCMKCLIP`.
- Dependencies/integration: depends on ATM ioctl numbering via `ATMIOC_CLIP`.
- Risks: tiny header, but values are protocol defaults that affect interoperability.
- Study notes: mostly historical companion to `atmarp.h`.
