# Research: sources/bpf-next/drivers/char/tpm/Makefile

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/Makefile`
- Builds the common TPM core as `tpm.o` from chip lifecycle, char-dev, protocol, eventlog, sysfs, buffer, and TPM2 space/session objects.
- Conditional object lists mirror Kconfig: ACPI adds `tpm_ppi.o` and `eventlog/acpi.o`; EFI/OF add eventlog backends; each transport/vendor driver is separately linked behind its config symbol.
- `tpm_tis_spi` is a composite object with optional `tpm_tis_spi_cr50.o`; ST33ZP24 is delegated to its own subdirectory.
- Integration role: this file defines the internal linkage boundary between generic TPM logic and bus/vendor transport modules.
- Risk/study note: object inclusion changes subsystem behavior materially; when tracing a symbol, verify whether its object is conditionally linked or always part of `tpm.o`.
