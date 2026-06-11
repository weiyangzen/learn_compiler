# Research: sources/bpf-next/arch/powerpc/crypto/aes-gcm-p10.S

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/crypto/aes-gcm-p10.S`
Purpose: Power10 stitched AES-GCM assembly core. Key symbols: `aes_p10_gcm_encrypt`, `aes_p10_gcm_decrypt`, `gcm_update`, numerous macros for saving VSRs, AES round batching, GHASH (`PPC_GHASH4x/1x`), partial-block handling, and `permx` data. Dependencies: PPC vector crypto instructions (`vcipher`, `vpmsumd`, etc.), context layouts from the glue code, endian/ABI conventions. Role: performs the hot path for 8-block and 1-block AES-CTR plus GHASH, including partial-block combination state kept in the GCM context. Risks/study: this is highly ABI-sensitive assembly; offsets like rounds at `240(6)` and partial length at `56(7)` must stay synchronized with C structs.
