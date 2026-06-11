# Research: sources/bpf-next/drivers/scsi/fnic/vnic_wq.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_wq.h`
Purpose: WQ register layout plus inline posting and completion-reclaim logic. Important symbols: `struct vnic_wq_ctrl`, `struct vnic_wq_buf`, `struct vnic_wq`, ownership helpers, `vnic_wq_post()`, and `vnic_wq_service()`. Dependencies/integration: used by normal FNIC transmit/work queues and referenced by copy-WQ code. Risks/study notes: macro alias `#define vnic_wq_next_desc fni_cwq_next_desc` looks misspelled/suspicious; posting only advances hardware on EOP, so multi-descriptor packets rely on caller discipline for SOP/EOP marking.
