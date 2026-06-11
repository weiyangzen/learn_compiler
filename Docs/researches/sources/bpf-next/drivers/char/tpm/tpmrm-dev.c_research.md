# Research: sources/bpf-next/drivers/char/tpm/tpmrm-dev.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpmrm-dev.c`
Purpose: resource-manager character device open/release path, giving each file descriptor a dedicated TPM2 command space. Important symbols: `struct tpmrm_priv`, `tpmrm_open()`, `tpm2_init_space()`, `tpm_common_open()`, `tpmrm_release()`, and exported `tpmrm_fops`. Dependencies/integration: layers on `tpm-dev.h` common file ops and TPM2 space management (`tpm_space`). Risks/study notes: only meaningful for TPM2-capable chips; failure path maps any `tpm2_init_space()` error to `-ENOMEM`, which may hide more specific causes.
