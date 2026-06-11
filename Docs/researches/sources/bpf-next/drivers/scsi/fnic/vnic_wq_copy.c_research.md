# Research: sources/bpf-next/drivers/scsi/fnic/vnic_wq_copy.c

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_wq_copy.c`
Purpose: copy-workqueue implementation for FCPIO host request descriptors. Important symbols: enable/disable with polling, `vnic_wq_copy_clean()`, `vnic_wq_copy_alloc/free()`, and `vnic_wq_copy_init()`. Dependencies/integration: uses generic ring allocation from `vnic_dev` and register layout/service helpers from `vnic_wq_copy.h`; intended for FNIC command-copy queues rather than standard Ethernet WQs. Risks/study notes: disable timeout returns `-ENODEV` rather than `-ETIMEDOUT`; clean path optionally services all outstanding descriptors with sentinel index `-1`.
