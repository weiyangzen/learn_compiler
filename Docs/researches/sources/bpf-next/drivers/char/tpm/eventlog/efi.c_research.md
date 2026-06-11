# Research: sources/bpf-next/drivers/char/tpm/eventlog/efi.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/eventlog/efi.c`
- Reads TPM2 firmware event logs from EFI configuration tables and optionally appends the EFI “final events” log.
- Key symbols: `tpm_read_log_efi()`, `efi.tpm_log`, `efi.tpm_final_log`, and `efi_tpm_final_log_size`.
- Dependencies: EFI global state, `memremap()/memunmap()`, `devm_kmemdup()`, `devm_krealloc()`, and TPM2-only firmware log structures.
- Integration role: second eventlog backend after ACPI; returns the log format version from EFI so callers pick TPM2 seq-ops.
- Risks/study notes: only TPM2 is supported here; final-log merge trusts EFI-provided sizes and subtracts `final_events_preboot_size`, so malformed firmware data would be a boundary-sensitive area.
