# Research: sources/bpf-next/drivers/char/tpm/tpm_crb_ffa.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_crb_ffa.c`
Purpose: FF-A transport glue for TPM CRB start-method operations defined by DEN0138; exports `tpm_crb_ffa_init()` and `tpm_crb_ffa_start()` for the generic CRB driver. Important symbols: `struct tpm_crb_ffa`, module param `busy_timeout_ms`, FF-A status/version constants, `__tpm_crb_ffa_send_receive()` retry loop, and probe-time ABI negotiation in `tpm_crb_ffa_probe()`. Dependencies/integration: depends on `linux/arm_ffa.h` direct messaging ops, optional 32-bit SMC mode, and a single global `tpm_crb_ffa` instance shared with the CRB core. Risks/study notes: singleton global state limits multi-device support; `IS_ERR_VALUE(tpm_crb_ffa)` on a pointer is unusual and worth checking against kernel ERR_PTR idioms; version acceptance logic is permissive/odd (`minor_version > 0 && minor_version < 0` is impossible), so ABI compatibility gating deserves scrutiny.
