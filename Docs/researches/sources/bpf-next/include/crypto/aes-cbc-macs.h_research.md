# Research: sources/bpf-next/include/crypto/aes-cbc-macs.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/aes-cbc-macs.h`
Purpose: prepared-key and streaming-context interfaces for AES-CMAC, AES-XCBC-MAC, and the internal AES-CBC-MAC helper used by CCM. Key symbols/config: `aes_cmac_key`, `aes_cmac_ctx`, one-shot and incremental CMAC APIs, `aes_xcbcmac_preparekey()`, and `aes_cbcmac_ctx` plus CBC-MAC update/final helpers. Dependencies/integration: depends on `crypto/aes.h` prepared AES encryption keys. Risks/study notes: CMAC/XCBC share update/final logic but differ in key preparation; comments explicitly warn that CBC-MAC is unsafe for variable-length messages and should only back AES-CCM.
