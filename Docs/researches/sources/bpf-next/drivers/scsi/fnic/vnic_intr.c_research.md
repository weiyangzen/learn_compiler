# Research: sources/bpf-next/drivers/scsi/fnic/vnic_intr.c

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_intr.c`
Purpose: minimal interrupt-control object lifecycle for vNIC interrupt resources. Important symbols: `vnic_intr_alloc()` binds `RES_TYPE_INTR_CTRL`, `vnic_intr_init()` programs coalescing/masking state, `vnic_intr_clean()` clears credits, and `vnic_intr_free()` drops the mapped control pointer. Dependencies/integration: uses `vnic_dev_get_res()` and register definitions from `vnic_intr.h`; intended to sit under higher-level FNIC MSI/MSI-X setup. Risks/study notes: no disable/wait logic here; masking/credit return behavior lives in header inlines.
