# Research: sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_ah.c

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_ah.c`
- Purpose: implements AH creation/query/destruction and simple MAD processing for `ocrdma`.
- Important symbols: `ocrdma_hdr_type_to_proto_num()`, `set_av_attr()` builds Ethernet/VLAN plus IPv4 or GRH headers into hardware AV memory, `ocrdma_create_ah()`, `ocrdma_query_ah()`, and `ocrdma_process_mad()` (performance-management reply path).
- Dependencies: neighbor/network headers, RDMA GID/address helpers, driver AV allocation/free helpers, VLAN/PFC state in `struct ocrdma_dev`, and AH ID export to userspace via `uctx->ah_tbl`.
- Integration role: translates RDMA AH attributes into RoCE Ethernet encapsulation metadata consumed by hardware send path.
- Risks: protocol/header selection is sensitive to `rdma_gid_attr_network_type`; VLAN fallback behavior may silently force VLAN 0 when PFC is enabled; `ocrdma_query_ah()` reconstructs attributes from packed AV contents and assumes exact header placement depending on VLAN-valid bit.
- Study notes: for IPv4 encapsulation, SGID/DGID are converted through `rdma_gid2ip`; otherwise a custom GRH-like structure is written after the Ethernet header.
