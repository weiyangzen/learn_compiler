# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib_qp_grp.c

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib_qp_grp.c`
Purpose: implements the usNIC “QP group” abstraction, which packages vNIC resources, forwarding flows, and state transitions behind a single `ib_qp`. Important symbols: `usnic_ib_qp_grp_create/destroy/modify`, resource chunk allocation helpers, flow creation/release for custom RoCE and UDP transports, and queue enable/disable paths. Dependencies/integration: coordinates `usnic_vnic` resources, `usnic_fwd` filters/QP enablement, transport socket/port reservation, debugfs, and sysfs QPN entries. Risks/study notes: state machine is much simpler than full verbs but must atomically manage filters and hardware enablement; VF binding to a UIOM PD and optional VF sharing are key study points.
