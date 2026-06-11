# Research: sources/bpf-next/drivers/scsi/qla4xxx/ql4_iocb.c

Source group: `group-003270-ab05843ac45f`
Grouped report: `Docs/researches/groups/group-003270-ab05843ac45f_research.md`

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_iocb.c`

- Purpose: request-ring management and IOCB construction for SCSI commands, markers, passthrough iSCSI PDUs, and mailbox-as-IOCB ping requests.
- Important symbols: `qla4xxx_space_in_req_ring`, `qla4xxx_get_req_pkt`, `qla4xxx_send_marker_iocb`, `qla4xxx_build_scsi_iocbs`, `qla4xxx_send_command_to_isp`, `qla4xxx_send_passthru0`, `qla4xxx_send_mbox_iocb`, and per-generation queue/complete functions.
- Dependencies/configuration: depends on request/response ring indices in `ha`, DMA-mapped scatterlists, SCSI command tags, IOCB struct layouts from `ql4_fw.h`, and `ha->isp_ops->queue_iocb()/rd_shdw_req_q_out()`.
- Integration role: this is the transmit-side data path. It turns Linux SCSI and iSCSI task objects into firmware queue entries and notifies the adapter by advancing the hardware producer register/doorbell.
- Risks: queue accounting is entirely manual (`request_in`, `req_q_count`, `iocb_cnt`) and easy to desynchronize; continuation entries are not zeroed before use; `qla4_82xx_queue_iocb()` computes `dbval` but ultimately writes only `ha->request_in`, which suggests stale or simplified doorbell logic.
- Study notes: the entry-count model matters. One command IOCB carries `COMMAND_SEG` DS segments; extra SG entries spill into `ET_CONTINUE` IOCBs, so `qla4xxx_calc_request_entries()` determines both ring-space checks and `hdr.entryCount`.
