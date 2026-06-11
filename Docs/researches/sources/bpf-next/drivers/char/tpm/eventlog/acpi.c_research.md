# Research: sources/bpf-next/drivers/char/tpm/eventlog/acpi.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/eventlog/acpi.c`
- Implements ACPI-backed firmware event log loading for `tpm_bios_log_setup()`, supporting both TPM1.2/TCPA and TPM2/TPM2-table formats.
- Key symbols: local `struct acpi_tcpa`, `tpm_is_tpm2_log()`, `tpm_read_log_acpi()`, and cleanup helper `tpm_bios_log_free()`.
- Dependencies: ACPI table lookup (`acpi_get_table()`), I/O memory mapping (`acpi_os_map_iomem()`), firmware log structures from `linux/tpm_eventlog.h`, and `struct tpm_chip` state from `tpm.h`.
- Integration role: first eventlog backend tried by `eventlog/common.c`; successful reads populate `chip->log.bios_event_log` and register a devm cleanup action.
- Risks/study notes: ACPI does not tie logs to a specific TPM, so multiple ACPI TPMs can read the same log; TPM2 path explicitly validates the first event as a SpecID event and returns `-ENODEV` so EFI can be tried next.
