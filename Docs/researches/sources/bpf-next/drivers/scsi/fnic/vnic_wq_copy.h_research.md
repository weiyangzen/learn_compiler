# Research: sources/bpf-next/drivers/scsi/fnic/vnic_wq_copy.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_wq_copy.h`
Purpose: lightweight copy-WQ data structure and inline queue operations. Important symbols: `struct vnic_wq_copy`, descriptor availability helpers, `vnic_wq_copy_next_desc()`, `vnic_wq_copy_post()`, `vnic_wq_copy_desc_process()`, and `vnic_wq_copy_service()`. Dependencies/integration: uses `struct fcpio_host_req` from `fcpio.h` and `struct vnic_wq_ctrl` from `vnic_wq.h`. Risks/study notes: service loop supports both bounded completion processing and “drain everything” mode with `completed_index == (u16)-1`; ring bookkeeping assumes one-slot-empty semantics.
