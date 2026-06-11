# Research: sources/bpf-next/drivers/virt/coco/guest/Kconfig

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/guest/Kconfig`
- Purpose: shared confidential-guest feature switches.
- Important configuration: `TSM_GUEST bool`; `TSM_REPORTS tristate` selects `TSM_GUEST` and `CONFIGFS_FS`; `TSM_MEASUREMENTS bool` selects `TSM_GUEST` and `CRYPTO_HASH_INFO`.
- Integration role: shared infrastructure for report providers and measurement-register export.
- Study notes: `TSM_REPORTS` is modular, `TSM_MEASUREMENTS` is bool-only.
