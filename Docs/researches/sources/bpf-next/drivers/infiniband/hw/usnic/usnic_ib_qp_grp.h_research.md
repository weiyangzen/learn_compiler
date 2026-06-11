# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib_qp_grp.h

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib_qp_grp.h`
Purpose: declarations for the QP-group abstraction. Important symbols: `struct usnic_ib_qp_grp`, `struct usnic_ib_qp_grp_flow`, external `min_transport_spec`, and helpers like `to_uqp_grp`. Dependencies/integration: this is the core contract between verbs code and the lower forwarding/vNIC/resource layers. Risks/study notes: `ib_qp` here is only a control wrapper around grouped hardware resources, not a conventional RDMA send/recv implementation.
