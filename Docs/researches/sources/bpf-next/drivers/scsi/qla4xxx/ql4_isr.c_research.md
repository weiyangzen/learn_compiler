# Research: sources/bpf-next/drivers/scsi/qla4xxx/ql4_isr.c

Source group: `group-003270-ab05843ac45f`
Grouped report: `Docs/researches/groups/group-003270-ab05843ac45f_research.md`

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_isr.c`

- Purpose: interrupt handling, response queue draining, status/sense decoding, mailbox/AEN processing, IRQ setup/teardown, and deferred DDB-change queueing.
- Important symbols: `qla4xxx_status_entry`, `qla4xxx_status_cont_entry`, `qla4xxx_process_response_queue`, `qla4xxx_isr_decode_mailbox`, `qla4xxx_intr_handler`, `qla4_82xx_intr_handler`, `qla4_83xx_intr_handler`, `qla4_8xxx_default_intr_handler`, `qla4xxx_process_aen`, and `qla4xxx_request_irqs`.
- Dependencies/configuration: depends on `ha->isp_ops`, ISR-visible register blocks, SCSI midlayer helpers (`scsi_set_resid`, `iscsi_session_failure`, `iscsi_conn_login_event`), workqueues/completions, and the AEN mailbox constants from `ql4_fw.h`.
- Integration role: this is the receive-side bridge from firmware back into the Linux SCSI/iSCSI stack. It translates completions, senses, timeouts, queue-full conditions, link changes, DDB changes, and firmware faults into driver flags, work items, and midlayer state changes.
- Risks: AEN processing is split between immediate interrupt-time handling and a fixed-size deferred queue; overflow explicitly loses events. Unknown response types or bad SRB handles trigger adapter reset. IRQ-mode selection is asymmetric: 82xx cannot fall back to legacy INTx.
- Study notes: mailbox traffic is multiplexed into synchronous command completion and async event streams by status code ranges. DDB change AENs are intentionally queued for DPC-style processing, while link/fatal/IP-state events mutate driver state directly in interrupt context.
