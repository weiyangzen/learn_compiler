# Research: sources/bpf-next/drivers/scsi/libfc/fc_rport.c

Source group: `group-003217-63464d15a509`
Grouped report: `Docs/researches/groups/group-003217-63464d15a509_research.md`

## `sources/bpf-next/drivers/scsi/libfc/fc_rport.c`
- Purpose: remote-port state machine. It handles discovery/login/logout against peer N_Ports, transport-class rport creation/deletion, FC-4 PRLI negotiation, timeout/retry, and incoming ELS servicing that requires an established session.
- Important symbols/config:
  - Rport states: `INIT`, `FLOGI`, `PLOGI_WAIT`, `PLOGI`, `PRLI`, `RTV`, `READY`, `ADISC`, `DELETE`.
  - Global ordered workqueue `rport_event_queue` serializes transport-facing event callbacks and deletion/restart behavior.
  - Provider hooks `fc_rport_fcp_init` and `fc_rport_t0_prov` define FC-4 PRLI behavior for FCP initiator and type-0 service pages.
- Dependencies/integration:
  - Tied to lport/discovery lists, transport-class `fc_remote_port_add/delete`, exchange resets, and provider tables in `fc_libfc.c`.
  - Uses `lport->tt.elsct_send` and generic frame helpers for all login/control exchanges.
- Integration role:
  - Outbound login ladder: `fc_rport_login()` -> FLOGI (for point-to-multipoint) / PLOGI -> PRLI -> RTV -> READY.
  - Inbound ELS handling: PLOGI/PRLI/PRLO/ADISC/RLS/RTV/LOGO requests are validated against rport state and answered locally.
  - READY/FAILED/LOGO/STOP events are delivered through callbacks after workqueue serialization, with transport rport allocation/deletion happening there.
- Risks:
  - Reference counting is central and manually documented; work items, ELS sends, lookup refs, and deletes all take/destroy refs.
  - Event/workqueue logic mixes state-machine progress with transport object lifetime; restart-vs-delete behavior depends on flags and retry counters.
  - Role compatibility gating (`fc_rport_compatible_roles`) can suppress PLOGI or reject requests, so service parameter negotiation is security- and topology-sensitive.
- Study notes:
  - Best reading order: object lifetime (`fc_rport_create/lookup/destroy`) -> event worker (`fc_rport_work`) -> login path (`enter_plogi/prli/rtv/ready`) -> inbound handlers.
  - Compare `fc_rport_prli_resp()` and `fc_rport_recv_prli_req()` to see how active/passive FC-4 providers cooperate during image-pair establishment.
