# Research: sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-aead.h

Source group: `group-001237-d7fd4e9b8c75`
Grouped report: `Docs/researches/groups/group-001237-d7fd4e9b8c75_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-aead.h`
Purpose: extern declarations for EIP93 AEAD algorithm templates plus the AEAD completion hook.  
Important symbols/configuration: exported template names cover CBC AES/DES/3DES, RFC3686 AES, plus declarations for CTR-AES and `ecb(null)` authenc variants.  
Dependencies: requires `struct eip93_alg_template` and `struct crypto_async_request` from other local headers.  
Integration role: consumed by `eip93-main.c` to build the registration table.  
Risks/study notes: several externs declared here are not defined in the visible `eip93-aead.c` subset (`*_ctr_aes`, `*_ecb_null`), so this header spans code outside the provided slice or may contain stale declarations.
