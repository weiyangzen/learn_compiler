# Research: sources/bpf-next/drivers/scsi/csiostor/csio_attr.c

Source group: `group-003191-9bb44fbe00ad`
Grouped report: `Docs/researches/groups/group-003191-9bb44fbe00ad_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_attr.c`
- Purpose: FC transport and sysfs-facing adaptation layer for the Chelsio FCoE driver.
- Important symbols: `csio_reg_rnode()`/`csio_unreg_rnode()` map driver rnodes to `fc_rport`s; `csio_lnode_async_event()` propagates FC events; `csio_fchost_attr_init()` and getters populate `fc_host_*` attributes; `csio_get_stats()` synthesizes `fc_host_statistics`; NPIV/vport lifecycle is handled by `csio_fcoe_alloc_vnp`, `csio_fcoe_free_vnp`, `csio_vport_create`, `csio_vport_disable`, `csio_vport_delete`; `csio_dev_loss_tmo_callbk()` converts FC transport timeouts into internal events; `csio_fc_transport_funcs` and `csio_fc_transport_vport_funcs` are the exported templates.
- Dependencies: FC transport APIs, Chelsio mailbox helpers, lnode/rnode/hw internals, firmware link-speed constants, workqueue/event infrastructure.
- Integration role: this file is the boundary between internal Chelsio state machines and Linux FC transport expectations for physical ports, remote ports, and NPIV virtual ports.
- Risks: several decisions use stringified lnode states (`csio_lnode_state_to_str`) instead of enums, which is brittle; VNP alloc/free paths retry mailbox commands with sleeps and lock drop/reacquire cycles; role updates assume `rn->rport` already exists when switching from unknown to initiator/target flags.
- Study notes: study `csio_fc_transport_funcs` first, then backtrack each callback into the local port/rport/vport implementation.
