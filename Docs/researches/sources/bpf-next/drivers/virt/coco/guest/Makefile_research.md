# Research: sources/bpf-next/drivers/virt/coco/guest/Makefile

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/guest/Makefile`
- Purpose: builds shared guest TSM pieces.
- Important configuration: `tsm_report.o` is composed from `report.o`; `tsm-mr.o` is built under `CONFIG_TSM_MEASUREMENTS`.
- Integration role: separates generic report/configfs transport from measurement-register sysfs support.
- Study notes: naming implies `tsm_report.o` module binary differs from the single source filename.
