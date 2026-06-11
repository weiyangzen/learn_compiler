# Research: sources/bpf-next/drivers/firmware/efi/tpm.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/efi/tpm.c`
Purpose: reserve EFI TPM event log memory and compute final-events table size. Important symbols are exported `efi_tpm_final_log_size`, `tpm2_calc_event_log_size()`, and `efi_tpm_eventlog_init()`. Dependencies: EFI table addresses, early remap helpers, memblock reservation, and TPM event-log parsing via `__calc_tpm2_event_size()`. Integration role: early boot setup that preserves firmware TPM logs for later consumers. Risks/study notes: final-events sizing depends on being able to parse the main log header/log format; parse failure invalidates the final table path and logs firmware-bug diagnostics.
