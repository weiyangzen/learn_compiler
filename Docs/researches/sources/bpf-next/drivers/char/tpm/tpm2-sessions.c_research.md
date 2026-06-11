# Research: sources/bpf-next/drivers/char/tpm/tpm2-sessions.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm2-sessions.c`
- Implements TPM2 HMAC sessions, salted session-key derivation, command/response HMAC verification, and optional parameter encryption/decryption.
- Key symbols: `struct tpm2_auth`, `tpm2_start_auth_session()`, `tpm2_end_auth_session()`, `tpm_buf_append_name()`, `tpm_buf_append_hmac_session()`, `tpm_buf_fill_hmac_session()`, `tpm_buf_check_hmac_response()`, and null-primary creation helpers.
- Dependencies: enabled only with `CONFIG_TCG_TPM2_HMAC`; relies on kernel crypto KPP/ECDH, SHA-256/HMAC, AES-CFB, randomness, and TPM2 context save/load helpers.
- Integration role: security overlay used by TPM2 command paths that want integrity/confidentiality on the TPM bus, and initialization hook from `tpm2_auto_startup()`.
- Risks/study notes: the trust model explicitly cannot protect the initial `CreatePrimary` against an active MITM; this file also manages sensitive material in memory, so cleanup/error paths matter.
