# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_common_pkt_hdr.h

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_common_pkt_hdr.h`
Purpose: tiny header for protocol constants used in custom usNIC packet/filter encoding. Important symbols: `USNIC_ROCE_GRH_VER`, `USNIC_PROTO_VER`, `USNIC_ROCE_GRH_VER_SHIFT`. Dependencies/integration: consumed by filter initialization in `usnic_fwd.h`. Risks/study notes: semantics are only visible indirectly via filter construction, not full packet parsing.
