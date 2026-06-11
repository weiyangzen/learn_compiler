# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_scsi.h

Source group: `group-003229-d24e8b71d358`
Grouped report: `Docs/researches/groups/group-003229-d24e8b71d358_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_scsi.h`
Purpose: local SCSI/FCP header for lpfc. It defines FCP wire-format structs, queue/task-management constants, OAS per-LUN metadata, and small list helpers used by `lpfc_scsi.c`.

Important symbols and configuration:
- CDB sizing: `LPFC_FCP_CDB_LEN` and `LPFC_FCP_CDB_LEN_32`, with matching `struct fcp_cmnd` and `struct fcp_cmnd32`.
- FCP response layout: `struct fcp_rsp` with status bit definitions (`RSP_LEN_VALID`, `SNS_LEN_VALID`, `RESID_OVER`, `RESID_UNDER`) and task-management response codes (`RSP_TM_*`).
- FCP command/task bits: queueing constants (`SIMPLE_Q`, etc.), TMF bits (`FCP_LUN_RESET`, `FCP_TARGET_RESET`, etc.), data-direction bits (`WRITE_DATA`, `READ_DATA`).
- Driver-owned transport metadata:
  - `struct lpfc_rport_data` wraps the target node pointer.
  - `struct lpfc_device_id` and `struct lpfc_device_data` identify a vport/target/lun triple and store OAS priority, enablement, and availability.
- Helpers/macros: `list_remove_head`, `list_get_first`, OAS traversal markers (`FIND_FIRST_OAS_LUN`, `NO_MORE_OAS_LUN`), fallback FC speed constants, and small sizing constants (`LPFC_SCSI_DMA_EXT_SIZE`, `LPFC_BPL_SIZE`, `TXRDY_PAYLOAD_LEN`).

Dependencies and integration role:
- Depends on kernel types like `struct scsi_lun`, `struct list_head`, `__be32`, and lpfc types declared elsewhere (`lpfc_hba`, `lpfc_nodelist`, `lpfc_name`).
- Serves as the contract between the SCSI datapath implementation and the rest of the lpfc driver, especially for FCP payload layout and OAS bookkeeping.

Risks and study notes:
- `struct fcp_rsp` and `struct fcp_cmnd*` are wire-format sensitive; endianness comments matter because the `.c` file frequently converts fields explicitly.
- `sdev->hostdata` can point either to `lpfc_rport_data` or `lpfc_device_data` depending on `cfg_fof`; that distinction starts from the types defined here.
- The header is small, but it encodes many magic bits later interpreted in completion/error paths, so it is worth reading before the large `.c` file.
