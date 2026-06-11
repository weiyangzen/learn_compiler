# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_transport.c

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_transport.c`
Purpose: transport helper layer for custom RoCE port reservation and UDP socket-based flow addressing. Important symbols: `usnic_transport_rsrv_port` / `unrsrv_port`, socket ref helpers `get_socket` / `put_socket`, `usnic_transport_sock_get_addr`, and init/fini for the RoCE bitmap allocator. Dependencies/integration: used by QP-group flow creation and debug formatting; transport enum comes from the uverbs ABI. Risks/study notes: RoCE port reservation is bitmap-based and only supports `USNIC_TRANSPORT_ROCE_CUSTOM`, socket address extraction requires IPv4 sockets, and reservation/free error handling logs but may silently continue in some invalid cases.
