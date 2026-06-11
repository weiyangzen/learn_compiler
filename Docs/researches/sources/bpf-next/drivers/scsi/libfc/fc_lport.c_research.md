# Research: sources/bpf-next/drivers/scsi/libfc/fc_lport.c

Source group: `group-003217-63464d15a509`
Grouped report: `Docs/researches/groups/group-003217-63464d15a509_research.md`

## `sources/bpf-next/drivers/scsi/libfc/fc_lport.c`
- Purpose: local-port state machine and control plane for libfc. It manages fabric login/logout, name server and management server registration, state-change registration, point-to-point setup, and FC BSG passthrough.
- Important symbols/config:
  - Extensive locking notes define hierarchy: `lport > disc`, `lport > rport`, `disc > rport`.
  - Lport states include `LPORT_ST_RESET`, `FLOGI`, `DNS`, `RNN_ID`/`RSPN_ID`/`RFT_ID`/`RFF_ID`, `FDMI`, `SCR`, `READY`, `LOGO`.
  - Constants for discovery timing and host attributes: `DNS_DELAY`, `MAX_CT_PAYLOAD`, `DISCOVERED_PORTS`, `NUMBER_OF_PORTS`.
  - BSG passthrough context is `struct fc_bsg_info`.
- Dependencies/integration:
  - Calls into discovery (`disc_start`, `disc_stop`), rport creation/login, exchange manager reset, FCP cleanup/abort hooks, and transport send ops.
  - Registers passive ELS provider via `fc_lport_els_prov`.
  - Updates `fc_host_*` transport attributes and emits vport link-state updates.
- Integration role:
  - Owns lport lifecycle entry points: `fc_fabric_login`, `fc_linkup`, `fc_linkdown`, `fc_fabric_logoff`, `fc_lport_destroy`, `fc_lport_reset`, `fc_lport_init/config`.
  - Receives unsolicited ELS/CT traffic through `fc_lport_recv()` and dispatches to lport-specific handlers or rport handlers.
  - Implements BSG ELS/CT passthrough request/response plumbing for userspace management.
- Risks:
  - The file openly documents broad mutex coverage and callback-driven lock-order pressure; state transitions are intentionally serialized but complex.
  - Reset paths affect discovery, rports, exchanges, and vports together, so sequencing bugs would be high impact.
  - BSG response assembly copies payload incrementally into SG lists under `lp_mutex`; large or fragmented replies are sensitive to correct sequencing.
- Study notes:
  - Main control-flow spine: reset/linkup -> `fc_lport_enter_flogi()` -> `fc_lport_flogi_resp()` -> DNS/NS/FDMI/SCR -> `fc_lport_enter_ready()`.
  - For point-to-point behavior, read `fc_lport_recv_flogi_req()` and `fc_lport_ptp_setup()` together.
