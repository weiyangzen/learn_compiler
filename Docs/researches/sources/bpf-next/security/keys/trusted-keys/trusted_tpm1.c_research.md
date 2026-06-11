# Research: sources/bpf-next/security/keys/trusted-keys/trusted_tpm1.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/trusted-keys/trusted_tpm1.c`
- Purpose: TPM-backed trusted-key backend, including TPM 1.2 sealing/unsealing logic and TPM 2 option parsing handoff.
- Important symbols/config: global `chip` and `digests`, many TPM 1.2 helpers (`TSS_rawhmac`, `TSS_authhmac`, `TSS_checkhmac*`, `osap`, `oiap`, `tpm_seal`, `tpm_unseal`), option parser `getoptions()`, `trusted_tpm_seal/unseal/get_random/init/exit`, and `trusted_key_tpm_ops`.
- Dependencies: TPM core APIs, TPM1 command packet construction, TPM2 helpers `tpm2_seal_trusted()` / `tpm2_unseal_trusted()` from `trusted_tpm2.c`, crypto SHA-1/hash info, and PCR extend support.
- Integration role: this is the most featureful backend, supporting migratable semantics, PCR policy/locking, key/blob auth values, TPM1 and TPM2 modes behind a shared trusted-key frontend.
- Risks: the TPM1 code manually constructs and parses binary TPM packets, so buffer offsets and HMAC coverage are brittle; option grammar is dense and TPM-version dependent; `pcrlock` mutates platform state after seal/unseal.
- Study notes: separate TPM1-specific paths from TPM2 dispatch early; `getoptions()` is a key study target because it defines the backend-specific datablob ABI.
