# Research: sources/bpf-next/include/uapi/linux/hdlc.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/hdlc.h`
Purpose: Small UAPI header for generic HDLC MTU/MRU sizing constants.
Important symbols: `HDLC_MAX_MTU` and `HDLC_MAX_MRU`.
Dependencies/integration: Referenced by networking/HDLC code and by interface-control headers that configure HDLC devices.
Risks/study notes: The disabled `#if 0` alternative shows historical sizing intent; current `HDLC_MAX_MRU` is policy, not derived mechanically.
