# Research: sources/bpf-next/drivers/char/tpm/tpm_loongson.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_loongson.c`
Purpose: TPM frontend for the Loongson security engine MFD block. Important symbols: `struct tpm_loongson_cmd`, simple `tpm_loongson_send()` / `recv()`, and probe-time setup of `SE_CMD_TPM`. Dependencies/integration: wholly depends on `loongson-se` engine abstractions (`loongson_se_init_engine`, command/data shared buffers, `loongson_se_send_engine_cmd`). Risks/study notes: no explicit remove path or error unwinding beyond probe failure; driver assumes returned command metadata in `command_ret` is valid and bounded by `buffer_size`.
