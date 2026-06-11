# Research: sources/bpf-next/drivers/virt/coco/sev-guest/Kconfig

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/sev-guest/Kconfig`
- Purpose: config entry for AMD SEV guest driver.
- Important configuration: `SEV_GUEST tristate`, default `m`, depends on `AMD_MEM_ENCRYPT`, selects `TSM_REPORTS`.
- Integration role: enables SNP guest request device plus TSM report provider.
- Study notes: help text emphasizes PSP communication and attestation/reporting.
