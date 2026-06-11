# Research: sources/bpf-next/drivers/char/tpm/eventlog/common.h

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/eventlog/common.h`
- Small interface layer exposing eventlog seq-ops and firmware-log reader entry points.
- Uses `#if defined(CONFIG_ACPI/CONFIG_OF/CONFIG_EFI)` stubs returning `-ENODEV`, letting common orchestration compile regardless of backend presence.
- Important exported symbols: `tpm1_ascii_b_measurements_seqops`, `tpm1_binary_b_measurements_seqops`, `tpm2_binary_b_measurements_seqops`.
- Integration role: keeps eventlog/common.c independent of per-platform compilation details.
- Study note: the stub pattern is important to understand the backend probing chain in `tpm_read_log()`.
