# Research: sources/bpf-next/drivers/scsi/bfa/bfa_fcs_lport.c

Source group: `group-003184-a8a2cb1784ef`
Grouped report: `Docs/researches/groups/group-003184-a8a2cb1784ef_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_fcs_lport.c`

Purpose: core Fibre Channel Services control plane for a logical port (`bfa_fcs_lport_s`) in the QLogic/Brocade HBA driver. This file owns lport lifecycle, unsolicited frame dispatch, topology-specific bringup, fabric service registration/discovery (NS/MS/FDMI/SCN), remote-port bookkeeping, and the virtual-port (`vport`) state machine.

Important symbols and configuration:
- `loop_alpa_map[]`: static ALPA-to-position map used to synthesize loop-topology peer discovery.
- `__port_action[]`: dispatch table selecting `init/online/offline` handlers for `BFA_FCS_FABRIC_UNKNOWN`, `SWITCHED`, `N2N`, and `LOOP`.
- Lport SM: `bfa_fcs_lport_sm_{uninit,init,online,offline,stopping,deleting}` handles create/online/offline/stop/delete and coordinates `rport_q` teardown via `RPSM_EVENT_DELETE` / `RPSM_EVENT_LOGO_IMP`.
- Unsolicited frame path: `bfa_fcs_lport_uf_recv()` special-cases PLOGI/ECHO/RNID/BLS/FC-GS, otherwise routes by source PID to `bfa_fcs_rport_uf_recv()`.
- Topology handlers:
  - Fabric: `bfa_fcs_lport_fab_{init,online,offline}` wires NS/SCN/MS submodules.
  - N2N: `bfa_fcs_lport_n2n_online()` uses PWWN ordering to decide who assigns PIDs and initiates PLOGI.
  - Loop: `bfa_fcport_get_loop_attr()` plus `bfa_fcs_lport_loop_online()` derive ALPA peers and create `rport`s.
- Service state machines:
  - FDMI: `bfa_fcs_lport_fdmi_sm_*`, request builders for `RHBA`, `RPRT`, `RPA`.
  - Management Server: `bfa_fcs_lport_ms_sm_*`, `PLOGI`, `GMAL`, `GFN`.
  - Name Server: `bfa_fcs_lport_ns_sm_*`, `PLOGI`, `RNN_ID`, `RSNN_NN`, `RSPN_ID`, `RFT_ID`, `RFF_ID`, `GID_FT`.
  - SCN: `bfa_fcs_lport_scn_sm_*`, `SCR`, RSCN parsing and rediscovery.
- Vport SM: `bfa_fcs_vport_sm_*` drives FDISC, retries, stop/delete cleanup, LOGO, and fabric-offline handling.
- Public entry points include `bfa_fcs_lport_attach/init/online/offline/stop/delete`, `bfa_fcs_vport_create/start/stop/delete`, stats accessors, and lookup helpers.

Dependencies and integration role:
- Relies heavily on FC frame builders/parsers (`fc_plogi_build`, `fc_ls_acc_build`, `fc_gid_ft_build`, `fc_fdmi_reqhdr_build`, `fc_plogi_parse`, etc.) and transport objects (`bfa_fcxp_*`).
- Coordinates with fabric/vf/vport/rport modules via helpers like `bfa_fcs_vf_lookup`, `bfa_fcs_fabric_set_fabric_name`, `bfa_fcs_rport_create`, `bfa_fcs_rport_plogi`, `bfa_fcs_rport_scn`.
- Pulls adapter/port metadata from HAL/IOC (`bfa_fcport_get_attr`, `bfa_ioc_get_adapter_*`, `bfa_lps_*`).
- Posts driver-visible logs and AENs through `bfad` (`BFA_LOG`, `bfad_im_post_vendor_event`).
- Acts as the glue layer between raw FC exchanges and higher-level device discovery/registration.

Risks and sharp edges visible here:
- Many asynchronous state machines with timers and deferred FCXP allocation waits; correctness depends on event ordering and cleanup on offline/delete.
- `bfa_fcs_lport_set_symname()` uses raw `strcpy()` into `port_cfg.sym_name.symname`; buffer safety depends entirely on caller discipline.
- FDMI payload building is manual and error-prone; `bfa_fcs_lport_fdmi_build_rhba_pyld()` has a suspicious BIOS-version branch using `fc_roundup(attr->len, ...)` before `attr->len` is set.
- Several paths assume frame/body sizes are valid; malformed length handling is minimal in helpers like ECHO/RNID processing.
- Loop/N2N discovery mutates PIDs and recreates `rport`s based on live topology data; stale PID/PWWN combinations are explicitly handled but are easy places for race/regression bugs.
- Some operations are intentionally partial/todo (`LOGO`/`PRLI` receive handling, loop init/offline no-ops, simple RNID topology data).

Study notes:
- Read this as layered SMs around one object: lport SM at top, then topology handlers, then NS/MS/FDMI/SCN sub-SMs, then vport as a sibling wrapper around an lport.
- The main discovery flows are:
  - Switched fabric: lport online -> NS registration -> optional `GID_FT` discovery -> MS/FDMI registration.
  - N2N: PWWN comparison decides FLOGI/PLOGI direction and PID assignment.
  - Loop: ALPA map becomes synthetic peer list.
- RSCN handling is split between targeted `rport` refresh (`*_scn`) and full NS rediscovery (`bfa_fcs_lport_ns_query()`).
- For ABI/protocol study, focus on the request/response builders and the exact accept/reject handling in NS/MS/FDMI/vport callbacks; that is where FC wire semantics are materialized.
