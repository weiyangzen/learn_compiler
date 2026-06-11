# Research: sources/bpf-next/drivers/scsi/fnic/vnic_rq.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_rq.h`
Purpose: RQ register definitions and inline software ownership/posting/service helpers. Important symbols: `struct vnic_rq_ctrl`, `struct vnic_rq_buf`, `struct vnic_rq`, block-sizing macros, and inline operations such as `vnic_rq_post()`, `vnic_rq_service()`, `vnic_rq_fill()`. Dependencies/integration: paired with `rq_enet_desc.h`-style descriptor codecs and CQ completions. Risks/study notes: ownership accounting uses the classic “keep one descriptor empty” model (`desc_count - desc_avail - 1`); posting only updates hardware every `VNIC_RQ_RETURN_RATE+1` descriptors, so batching behavior is deliberate.
