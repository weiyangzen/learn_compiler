# Research: sources/bpf-next/include/scsi/fc/fc_fcp.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/scsi/fc/fc_fcp.h`
- Purpose: Fibre Channel Protocol for SCSI definitions: command, transfer-ready, response, retransmission, and feature bits.
- Important symbols: `struct fcp_cmnd`/`fcp_cmnd32`, `struct fcp_txrdy`, `struct fcp_resp`, `struct fcp_resp_ext`, `struct fcp_srr`; flag sets for task attributes, task management, data direction, residual/status handling, and feature advertisement.
- Dependencies/integration: included broadly by `fc_frame.h`, `libfc.h`, and SCSI/FC transport code.
- Risks: multiple valid response layouts exist, including optional omission of the extension block per the comment; consumers must interpret `fr_flags` before assuming the extended residual/sense/response fields exist.
- Study notes: command/response layout and flag interpretation are central when reading libfc I/O completion code.
