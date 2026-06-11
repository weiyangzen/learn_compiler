# Research: sources/bpf-next/drivers/virt/coco/arm-cca-guest/Kconfig

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/arm-cca-guest/Kconfig`
- Purpose: defines the Arm CCA guest attestation driver option.
- Important configuration: `config ARM_CCA_GUEST`, `tristate`, depends on `ARM64`, selects `TSM_REPORTS`.
- Integration role: enables the Arm Realm attestation provider to plug into shared TSM report configfs.
- Risks/study notes: help text indicates user-visible function is attestation report retrieval from RMM.
