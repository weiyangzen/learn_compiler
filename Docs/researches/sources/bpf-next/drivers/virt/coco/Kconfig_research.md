# Research: sources/bpf-next/drivers/virt/coco/Kconfig

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/Kconfig`
- Purpose: top-level menu aggregation for confidential-computing guest drivers under `drivers/virt/coco`.
- Important configuration: gated by `if VIRT_DRIVERS`; sources sub-Kconfig files for EFI secrets, pKVM, SEV, TDX, Arm CCA, and generic guest collateral; defines bare `config TSM bool`.
- Dependencies/integration: `TSM` is a common umbrella symbol used by `tsm-core.o` in the Makefile.
- Risks/study notes: this file is policy-only; the main thing to track is which subdrivers select shared guest features like `TSM_REPORTS` and `TSM_MEASUREMENTS`.
