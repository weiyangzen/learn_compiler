# Research: sources/bpf-next/drivers/base/auxiliary_sysfs.c

Source group: `group-001052-3aebeba01aa9`
Grouped report: `Docs/researches/groups/group-001052-3aebeba01aa9_research.md`

## `sources/bpf-next/drivers/base/auxiliary_sysfs.c`
Purpose: optional sysfs support for exposing IRQ numbers under auxiliary devices. Important symbols are `struct auxiliary_irq_info`, `auxiliary_irq_dir_prepare()`, `auxiliary_device_sysfs_irq_add()`, and `auxiliary_device_sysfs_irq_remove()`.

Dependencies/integration: depends on `auxiliary_device` carrying a `sysfs` sub-structure with a mutex, XArray, and `irq_dir_exists`; built only when the auxiliary bus sysfs support is enabled by Makefile conditions. Risks/study notes: callers must ensure uniqueness and balanced add/remove per IRQ; attributes are data-less filenames, so the value is encoded entirely by the filename.
