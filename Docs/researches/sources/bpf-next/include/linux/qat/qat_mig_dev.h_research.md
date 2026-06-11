# Research: sources/bpf-next/include/linux/qat/qat_mig_dev.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/qat/qat_mig_dev.h`
Purpose: Intel QAT VF migration-device interface. Important symbols are `struct qat_mig_dev` with saved state/setup buffers and sizes, plus lifecycle APIs such as `qat_vfmig_create/init/open/suspend/save_state/load_state/destroy`. Integration is virtualization/migration support tied to PCI VFs and accelerator parent state; risk is that setup/state buffer sizing is externally significant and must match producer/consumer expectations exactly.
