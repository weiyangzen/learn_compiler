# Research: sources/bpf-next/drivers/char/tpm/tpm_ftpm_tee.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_ftpm_tee.c`
Purpose: firmware TPM transport over a TEE trusted application, centered on `ftpm_tee_tpm_op_send()` and shared-memory command/response exchange. Important symbols: TA UUID `ftpm_ta_uuid`, `FTPM_OPTEE_TA_SUBMIT_COMMAND`, `ftpm_tee_probe_generic()`, and `ftpm_tee_remove_generic()`. Dependencies/integration: uses the TEE client API (`tee_client_open_context/session`, `tee_shm_alloc_kernel_buf`, `tee_client_invoke_func`) and registers both a generic platform driver and an OP-TEE client driver against the same helper. Risks/study notes: shutdown frees TEE resources without unregistering the TPM chip; dual registration paths may expose lifetime asymmetry; response-length validation is solid, but shared-memory layout is ABI-sensitive (`MAX_COMMAND_SIZE` + `MAX_RESPONSE_SIZE` fixed split).
