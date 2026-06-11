# Research: sources/bpf-next/drivers/char/tpm/tpm_ftpm_tee.h

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_ftpm_tee.h`
Purpose: shared constants and private-state definition for the fTPM TEE driver. Important symbols: command IDs `FTPM_OPTEE_TA_SUBMIT_COMMAND` / `FTPM_OPTEE_TA_EMULATE_PPI`, size limits `MAX_COMMAND_SIZE` and `MAX_RESPONSE_SIZE`, and `struct ftpm_tee_private`. Dependencies/integration: ties the TPM core object to a TEE session/context/shared-memory object. Risks/study notes: buffer sizes are hard ABI limits; any TA-side change requires matching kernel-side updates.
