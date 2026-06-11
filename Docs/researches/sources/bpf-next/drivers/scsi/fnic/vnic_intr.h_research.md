# Research: sources/bpf-next/drivers/scsi/fnic/vnic_intr.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_intr.h`
Purpose: interrupt-control register layout plus inline operations for mask/unmask and credit return. Important symbols: `struct vnic_intr_ctrl`, `struct vnic_intr`, timer constants, and helpers `vnic_intr_return_credits()`, `vnic_intr_return_all_credits()`, `vnic_intr_credits()`, `vnic_intr_legacy_pba()`. Dependencies/integration: paired with `vnic_intr.c` and generic device resources. Risks/study notes: `int_credit_return` packs credits, unmask, and reset-timer bits into one register write; callers must preserve the hardware contract exactly.
