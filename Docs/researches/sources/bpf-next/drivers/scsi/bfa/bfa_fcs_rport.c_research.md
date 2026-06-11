# Research: sources/bpf-next/drivers/scsi/bfa/bfa_fcs_rport.c

Source group: `group-003185-fcc76dcd0b97`
Grouped report: `Docs/researches/groups/group-003185-fcc76dcd0b97_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_fcs_rport.c`
- Purpose: Fibre Channel remote-port lifecycle for the BFA FCS layer. This file owns login/discovery/logout handling, unsolicited ELS processing, HAL handoff (`bfa_rport_*`), and a smaller “remote port features” (`rpf`) sub-state machine for RPSC2 speed discovery.
- Important symbols/configuration: `bfa_fcs_rport_del_timeout` and `bfa_fcs_rport_max_logins` are global tunables; `struct bfa_fcs_rport_sm_table_s` plus `bfa_fcs_rport_sm_*` functions implement the main FSM; key send/response paths are `bfa_fcs_rport_send_plogi`, `*_adisc`, `*_nsdisc`, `*_logo`; public entry points include `bfa_fcs_rport_create*`, `bfa_fcs_rport_plogi*`, `bfa_fcs_rport_uf_recv`, `bfa_fcs_rport_get_attr`.
- Dependencies: tightly coupled to FCS lport/fabric/itnim objects, FC frame builders/parsers (`fc_*_build`, `fc_adisc_rsp_parse`), FCXP transport allocation/send APIs, BFA timers, and HAL callbacks (`bfa_cb_rport_online/offline`, `bfa_rport_create/online/speed`).
- Integration role: bridges fabric events and ELS exchanges into SCSI/ITNIM state, then into firmware/HAL rport objects. The RPF submodule only activates for switched/Brocade fabrics and updates firmware with discovered remote speed.
- Risks: `rport_sm_table` is used by `bfa_rport_sm_to_state()` as if it were sentinel-terminated, but the table shown has no terminator; it also omits some later states (`fc4_off_delete`, `delete_pending`), so unknown states can walk past the array. `bfa_fcs_rport_timeout()` increments PLOGI timeout stats for every timer use, including delete/NS retry paths, so timeout accounting is conflated. The duplicate forward declaration of `bfa_fcs_rport_sm_nsdisc_sent` is harmless but indicates drift.
- Study notes: focus first on the happy-path chain `uninit -> plogi_sending/plogi -> fc4_fcs_online -> hal_online -> online`, then on offline teardown (`fc4_offline`, `hcb_offline`, `offline`). The “twin” detection in `bfa_fcs_rport_plogi_response()` is the main address-change reconciliation path when WWN stays constant but PID changes.
