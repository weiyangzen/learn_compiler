# Research: sources/bpf-next/drivers/scsi/snic/snic_disc.c

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/snic_disc.c`
- Purpose: discovery path for firmware-reported targets: queue report-targets requests, create/delete `snic_tgt` devices, schedule SCSI scans, and handle discovery restarts.
- Important symbols/deps: `snic_queue_report_tgt_req`, `snic_report_tgt_cmpl_handler`, `snic_tgt_create`, `snic_handle_tgt_disc`, `snic_disc_start`, `snic_tgt_del_all`; depends on firmware target lists (`struct snic_tgt_id`), DMA-mapped response buffers, the global ordered workqueue, and SCSI target/device APIs.
- Risks/study notes: discovery is asynchronous and stateful (`disc.state`, `req_cnt`, `rtgt_*`), so restart behavior under repeated events is worth tracing; response-buffer ownership moves between ISR/completion context and workqueue context; target teardown blocks/unblocks SCSI targets and aborts outstanding IO before removing the device.
