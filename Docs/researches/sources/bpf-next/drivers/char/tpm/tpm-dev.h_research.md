# Research: sources/bpf-next/drivers/char/tpm/tpm-dev.h

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm-dev.h`
- Private header for TPM char-device state and helper declarations.
- Defines `struct file_priv`, which carries per-open buffered command/response state, async work items, timer, waitqueue, and optional `tpm_space`.
- Integration role: shared contract between `tpm-dev.c` and `tpm-dev-common.c`.
- Study note: `data_buffer` is fixed at `TPM_BUFSIZE`, so user writes are bounded before transmission.
