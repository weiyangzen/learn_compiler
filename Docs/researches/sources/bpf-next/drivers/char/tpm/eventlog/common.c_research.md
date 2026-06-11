# Research: sources/bpf-next/drivers/char/tpm/eventlog/common.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/eventlog/common.c`
- Central event-log orchestration: chooses ACPI, then EFI, then OF backends, and exposes logs through `securityfs`.
- Key symbols: `tpm_read_log()`, `tpm_bios_log_setup()`, `tpm_bios_log_teardown()`, and `tpm_bios_measurements_ops` wrapping seq-file open/release with TPM device refcounting.
- Dependencies: `securityfs`, seq_file API, backend readers declared in `common.h`, and seq ops implemented in `tpm1.c`/`tpm2.c`.
- Integration role: called during `tpm_chip_register()`; creates `<securityfs>/<chip>/binary_bios_measurements`, plus `ascii_bios_measurements` for TPM1 only.
- Risks/study notes: virtual TPMs skip eventlog setup entirely; backend fallback semantics depend on `-ENODEV` specifically, so other errors stop probing.
