# Research: sources/bpf-next/drivers/crypto/ccp/sev-dev.h

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/sev-dev.h`
- Purpose: internal SEV driver state and exported helper declarations.
- Important symbols: `SEV_CMDRESP_*` bit masks, `struct sev_misc_dev`, `struct sev_device` with command buffers, cached platform/SNP status, feature info, TSM state, and waitqueue/IRQ state.
- Dependencies/integration: shared across SEV implementation files and by the parent PSP/SP code. Declares exported helpers for firmware commands, TIO, and HV-fixed page allocation.
- Risks: dual command buffers (`cmd_buf`, `cmd_buf_backup`) support limited recursion only; callers must respect that constraint through `__sev_do_cmd_locked()`.
- Study notes: this header is a concise map of what SEV runtime state the driver actually persists.
