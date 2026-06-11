# Research: sources/bpf-next/drivers/virt/coco/Makefile

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/Makefile`
- Purpose: build wiring for confidential-computing drivers.
- Important configuration: subdirectories are keyed off `CONFIG_EFI_SECRET`, `CONFIG_ARM_PKVM_GUEST`, `CONFIG_SEV_GUEST`, `CONFIG_INTEL_TDX_GUEST`, `CONFIG_ARM_CCA_GUEST`; `tsm-core.o` is built under `CONFIG_TSM`, and shared guest code under `CONFIG_TSM_GUEST`.
- Integration role: shows the split between provider-specific guest drivers and shared TSM infrastructure.
- Study notes: note the symbol mismatch for TDX here vs `TDX_GUEST_DRIVER` in the subdir Kconfig; the subdir is entered via `CONFIG_INTEL_TDX_GUEST`, while the module object is controlled inside that subdir.
