# Research: sources/bpf-next/drivers/scsi/fnic/vnic_cq.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_cq.h`
Purpose: completion-queue register definitions plus the hot-path inline CQ service loop. Important symbols: `struct vnic_cq_ctrl`, `struct vnic_cq`, symbol-renaming macros to avoid ENIC collisions, and `vnic_cq_service()` which iterates descriptors until color flips, callback stops, or `work_to_do` is reached. Dependencies/integration: needs `cq_desc_dec()` from `cq_desc.h` and base ring/device types from `vnic_dev.h`; callback drives queue-specific completion handling in FNIC. Risks/study notes: correctness depends on descriptor color protocol and `last_color` flipping on wrap; callback return nonzero is a backpressure/stop signal, so callers must define that contract carefully.
