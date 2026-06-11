# Research: sources/bpf-next/drivers/scsi/elx/efct/efct_lio.c

Source group: `group-003196-b74fead65498`
Grouped report: `Docs/researches/groups/group-003196-b74fead65498_research.md`

## `sources/bpf-next/drivers/scsi/elx/efct/efct_lio.c`
Purpose: Linux LIO target fabric integration for EFCT, including configfs WWN/TPG management, session create/destroy, command/TMF plumbing, SG mapping, and command completion handoff.

Important symbols/configuration:
- `lio_wq`: ordered workqueue serializing session create/delete interactions with LIO.
- WWN parsing/formatting helpers: `efct_format_wwn()`, `efct_lio_parse_wwn()`, `efct_lio_parse_npiv_wwn()`.
- Configfs enable handlers for physical and NPIV TPGs: `efct_lio_tpg_enable_store()`, `efct_lio_npiv_tpg_enable_store()`.
- Target-core fabric ops tables: `efct_lio_ops`, `efct_lio_npiv_ops`.
- Session lifecycle: `efct_scsi_new_initiator()`, `efct_lio_setup_session()`, `efct_scsi_del_initiator()`, `efct_lio_remove_session()`, `efct_session_cb()`.
- Command data path:
  - `efct_scsi_recv_cmd()` initializes `se_cmd` and submits into target core.
  - `efct_lio_write_pending()`, `efct_lio_queue_data_in()`, `efct_lio_datamove_done()`, `efct_lio_send_resp()`, `efct_lio_queue_status()`.
- TMF path: `efct_scsi_recv_tmf()`, `efct_lio_queue_tm_rsp()`, `efct_lio_tmf_done()`.

Dependencies:
- Heavy dependency on Linux target core (`target_*`, `core_tpg_register`, configfs attributes).
- Calls EFCT SCSI wrappers (`efct_scsi_send_resp`, `efct_scsi_send_rd_data`, `efct_scsi_recv_wr_data`, `efct_scsi_tgt_abort_io`).
- Uses FC vport helpers for NPIV (`fc_vport_create`, `fc_vport_terminate`).

Integration role:
- Adapts incoming EFCT FCP commands/TMFs to LIO’s `se_cmd`/`se_session` model and exposes the adapter as a target fabric named `efct` / `efct_npiv`.

Risks:
- Session workqueue serialization helps, but state spans workqueue, EFC node callbacks, and configfs operations.
- Several failure paths free or return early after partial target-core setup; these are easy places for leaks or stale node/session pointers.
- Data-path direction naming is confusing (`DMA_TO_DEVICE` used for initiator writes to target) and must be interpreted in kernel DMA semantics, not FC wording.

Study notes:
- Read together with `efct_lio.h` for states and container structs.
- The command flow is: unsolicited FCP cmd -> `efct_scsi_recv_cmd()` -> target-core callbacks -> `queue_data_in`/`write_pending`/`queue_status` -> EFCT SCSI helpers.
