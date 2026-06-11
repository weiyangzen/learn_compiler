# Research: sources/bpf-next/drivers/char/tpm/tpm_nsc.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_nsc.c`
Purpose: National Semiconductor TPM driver speaking the NSC host interface via Super I/O indexed registers plus a 2-byte data window. Important symbols: `wait_for_stat()`, `nsc_wait_for_ready()`, `tpm_nsc_send()/recv()/cancel()`, manual platform-device creation in `init_nsc()`, and Super I/O index helpers. Dependencies/integration: not bus-enumerated conventionally; module init probes the Super I/O directly, allocates a synthetic platform device, then registers a TPM chip. Risks/study notes: unusual lifetime management (`pdev->dev.release = tpm_nsc_remove`) mixes resource cleanup with device release; hardcoded Super I/O assumptions make portability narrow; timing is polling-based and long.
