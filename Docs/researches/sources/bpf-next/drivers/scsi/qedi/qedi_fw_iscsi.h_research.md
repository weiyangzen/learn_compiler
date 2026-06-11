# Research: sources/bpf-next/drivers/scsi/qedi/qedi_fw_iscsi.h

Source group: `group-003255-df3d8acbd7a8`
Grouped report: `Docs/researches/groups/group-003255-df3d8acbd7a8_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi_fw_iscsi.h`
Purpose: public interface for iSCSI firmware task builders.

Important symbols/configuration:
- `struct iscsi_task_params`: common per-task inputs including context pointer, SQE pointer, IO sizes, connection ID, task ID, and CQ RSS number.
- `struct iscsi_conn_params`: session/connection limits used for RW task setup (`first_burst_length`, `max_send_pdu_length`, `max_burst_length`, `initial_r2t`, `immediate_data`).
- Declares all `init_initiator_*` and `init_cleanup_task()` entry points.

Dependencies:
- Includes `qedi_fw_scsi.h`; callers must already have QEDI/QED HSI types in scope.

Integration role:
- Clean boundary between protocol logic (`qedi_fw.c`) and HSI context formatting (`qedi_fw_api.c`).

Risks:
- Interface is small but heavily relied upon; incorrect field initialization by callers would propagate straight into firmware state.

Study notes:
- This header is the best quick inventory of supported task types.
