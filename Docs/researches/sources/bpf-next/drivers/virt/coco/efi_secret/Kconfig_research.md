# Research: sources/bpf-next/drivers/virt/coco/efi_secret/Kconfig

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/efi_secret/Kconfig`
- Purpose: config entry for exposing EFI confidential-computing secret area via `securityfs`.
- Important configuration: `EFI_SECRET` depends on `EFI && (X86_64 || ARM64)`, selects `EFI_COCO_SECRET` and `SECURITYFS`.
- Integration role: targeted at guests where firmware injects secrets into the EFI secret area.
- Study notes: deletion semantics are part of the contract: deleting a file wipes memory.
