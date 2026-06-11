# Research: sources/bpf-next/include/uapi/linux/if_infiniband.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/if_infiniband.h`
Purpose: Minimal InfiniBand network-interface constant header.
Important symbols: `INFINIBAND_ALEN` defining IPoIB hardware address length.
Dependencies/integration: Standalone constant likely consumed by generic networking code and userspace that formats link-layer addresses.
Risks/study notes: Extremely small header; the main study point is that IPoIB uses 20-byte link-layer addresses rather than Ethernet-like 6-byte ones.
