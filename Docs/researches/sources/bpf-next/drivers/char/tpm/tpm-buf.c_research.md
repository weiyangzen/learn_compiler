# Research: sources/bpf-next/drivers/char/tpm/tpm-buf.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm-buf.c`
- Utility layer for constructing and parsing TPM command/response buffers on a single page of storage.
- Key symbols: `tpm_buf_init/reset/destroy`, sized-buffer variants for TPM2B, append helpers (`u8/u16/u32/handle`), and read helpers with boundary tracking.
- Dependencies: TPM header formats from public Linux TPM headers and internal `struct tpm_buf` semantics from included headers.
- Integration role: foundational helper used throughout TPM1/TPM2 command code, session code, and sysfs/protocol helpers.
- Risks/study notes: append overflow and read boundary errors are sticky flags, often logged via `WARN`; callers need to respect the distinction between command buffers and TPM2B buffers.
