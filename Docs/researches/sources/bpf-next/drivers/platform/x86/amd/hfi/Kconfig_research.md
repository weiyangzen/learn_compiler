# Research: sources/bpf-next/drivers/platform/x86/amd/hfi/Kconfig

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/hfi/Kconfig`
- Purpose: build-time gate for AMD heterogeneous-core hardware feedback support.
- Key symbols/config: `AMD_HFI` depends on `ACPI`, `CPU_SUP_AMD`, and `SCHED_MC_PRIO`.
- Dependencies/integration: explicitly tied to scheduler support for per-core priority/ITMT-like behavior.
- Risks/study notes: feature is bool-only here, so it is built-in rather than modular when enabled.
