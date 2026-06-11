# Research: sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-hash.c

Source group: `group-001237-d7fd4e9b8c75`
Grouped report: `Docs/researches/groups/group-001237-d7fd4e9b8c75_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-hash.c`
Purpose: implements async hash and HMAC offload for MD5, SHA1, SHA224, and SHA256 on EIP93.  
Important symbols/configuration: request lifecycle is `eip93_hash_init/update/final/finup/digest/export/import`; HMAC key setup is `eip93_hash_hmac_setkey()`; `eip93_send_hash_req()` emits descriptors; `__eip93_hash_init()` contains the special HMAC final-block workaround.  
Dependencies: Linux ahash API, digest constants/zero-message digests, DMA mapping, descriptor ring submission, and shared HMAC setup from `eip93-common.c`.  
Integration role: provides both base hashes and HMACs, and is also used indirectly by `eip93_hmac_setkey()` callers in AEAD setup through self-hosted `*-eip93` hash algorithms.  
Risks/study notes: the code explicitly works around hardware limitations for zero-length hashing and multi-block HMAC by delaying `CMD_HMAC` until the last descriptor; request-scoped DMA objects are managed carefully, but the same TO-device / FROM-device SA-state direction asymmetry is visible here too.
