# Research: sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-cipher.c

Source group: `group-001237-d7fd4e9b8c75`
Grouped report: `Docs/researches/groups/group-001237-d7fd4e9b8c75_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-cipher.c`
Purpose: implements async skcipher offload for DES/3DES/AES ECB/CBC/CTR/RFC3686.  
Important symbols/configuration: `eip93_skcipher_setkey()`, `eip93_skcipher_crypt()`, `eip93_skcipher_encrypt()/decrypt()`, result handler, and algorithm templates with Linux crypto registration metadata.  
Dependencies: AES/DES key validation, request validation from `eip93-common.c`, DMA mapping, descriptor submission, and template flags sourced from `eip93-main.h`.  
Integration role: builds request context for the generic descriptor path; `eip93-main.c` registers these algorithms and dispatches completions back through `eip93_skcipher_handle_result()`.  
Risks/study notes: decrypt sets `EIP93_SA_CMD_DIRECTION_IN` in the shared SA record and encrypt does not visibly clear it; SA record DMA mapping appears per-request but unmapping is deferred to `cra_exit`; ECB/CBC enforce block-multiple lengths in software before submission.
