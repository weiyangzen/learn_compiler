# Research: sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-aes.h

Source group: `group-001237-d7fd4e9b8c75`
Grouped report: `Docs/researches/groups/group-001237-d7fd4e9b8c75_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-aes.h`
Purpose: small declaration header for AES skcipher templates.  
Important symbols/configuration: `eip93_alg_ecb_aes`, `eip93_alg_cbc_aes`, `eip93_alg_ctr_aes`, `eip93_alg_rfc3686_aes`.  
Dependencies: only `struct eip93_alg_template`.  
Integration role: lets `eip93-main.c` register AES cipher algorithms without including the implementation file.  
Risks/study notes: no logic here; it is purely part of the module’s algorithm inventory surface.
