# Research: sources/bpf-next/drivers/scsi/fnic/vnic_cq_copy.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_cq_copy.h`
Purpose: variant CQ service helper for copy-workqueue completions represented as `struct fcpio_fw_req` rather than generic `cq_desc`. Important symbols: inline `vnic_cq_copy_service()` and `fcpio_color_dec()`-based color extraction. Dependencies/integration: ties CQ machinery to FCPIO firmware request/result formats from `fcpio.h`; likely used for FNIC copy-WQ completion processing. Risks/study notes: same ring-color assumptions as normal CQ service; no bounds or descriptor-type validation beyond color.
