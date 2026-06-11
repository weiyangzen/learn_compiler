# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_fwd.h

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_fwd.h`
Purpose: interface and inline helpers for the forwarding subsystem. Important symbols: `struct usnic_fwd_dev`, `struct usnic_fwd_flow`, `struct usnic_filter_action`, plus inline filter builders `usnic_fwd_init_usnic_filter` and `usnic_fwd_init_udp_filter`. Dependencies/integration: bridges RDMA transport specs to ENIC filter formats and queue-steering actions. Risks/study notes: inline filter helpers encode transport/protocol details directly, so ABI and firmware filter expectations are coupled here.
