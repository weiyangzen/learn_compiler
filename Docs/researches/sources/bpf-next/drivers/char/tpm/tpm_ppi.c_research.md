# Research: sources/bpf-next/drivers/char/tpm/tpm_ppi.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_ppi.c`
Purpose: ACPI Physical Presence Interface sysfs implementation exposing version, pending request, transition action, response, and supported operations under `ppi/`. Important symbols: PPI DSM GUID/function IDs, `tpm_eval_dsm()`, request/response show/store helpers, global operation cache guarded by `tpm_ppi_lock`, and `tpm_add_ppi()`. Dependencies/integration: attaches to `tpm_chip` only when ACPI DSM support is present; relies on BIOS-specific DSM calling conventions and PPI version quirks. Risks/study notes: cache is global, not per-chip, so multiple TPM devices would share state incorrectly; many branches exist solely for firmware compatibility because real BIOSes violate the spec.
