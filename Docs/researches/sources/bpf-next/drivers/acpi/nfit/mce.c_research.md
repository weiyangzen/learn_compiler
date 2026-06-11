# Research: sources/bpf-next/drivers/acpi/nfit/mce.c

Source group: `group-001033-764b7855e8f0`
Grouped report: `Docs/researches/groups/group-001033-764b7855e8f0_research.md`

## `sources/bpf-next/drivers/acpi/nfit/mce.c`
- Purpose: machine-check notifier that reacts to uncorrectable memory errors by matching the faulting address against registered NFIT persistent-memory SPAs, recording badranges, notifying regions, and optionally triggering ARS rescans.
- Important symbols/config: `nfit_handle_mce()`, notifier block `nfit_mce_dec`, and exported `nfit_mce_register()` / `nfit_mce_unregister()`.
- Dependencies/integration, risks, study notes: uses global NFIT descriptor lists from `nfit.h` plus x86 MCE helpers; only PM SPAs are considered, alignment is derived from `MCI_MISC_ADDR_LSB()`, and failure paths are best-effort, so this is recovery plumbing rather than authoritative diagnosis.
