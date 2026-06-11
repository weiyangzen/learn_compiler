# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_vport.h

Source group: `group-003230-c0143aa3a20e`
Grouped report: `Docs/researches/groups/group-003230-c0143aa3a20e_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_vport.h`
- Purpose: declares LPFC vport control/data structures and public entry points.
- Important symbols/config: `struct vport_info` exposes link type, state, failure reason, WWNs, and capacity counters; `struct vport_data` carries creation parameters; return codes are `VPORT_OK`, `VPORT_ERROR`, `VPORT_INVAL`, `VPORT_NOMEM`, `VPORT_NORESOURCES`; `DID_VPORT_ERROR` is the host-byte error for failed virtual links.
- Dependencies: `Scsi_Host`, LPFC HBA types, and FC vport state enums.
- Integration role: small control-plane header shared by vport management code and callers that need to create/delete/query virtual ports.
- Risks: these structs behave like an external control ABI; field semantics and return codes need to stay stable if other code or tooling consumes them.
- Study notes: compare `vport_info` failure/state fields against how `lpfc_vport_set_state()` maps transport states in `lpfc_vport.c`.
