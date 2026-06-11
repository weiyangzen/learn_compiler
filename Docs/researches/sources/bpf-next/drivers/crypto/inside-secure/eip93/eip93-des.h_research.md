# Research: sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-des.h

Source group: `group-001237-d7fd4e9b8c75`
Grouped report: `Docs/researches/groups/group-001237-d7fd4e9b8c75_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-des.h`
Purpose: declaration header for DES/3DES skcipher templates.  
Important symbols/configuration: `eip93_alg_ecb_des`, `eip93_alg_cbc_des`, `eip93_alg_ecb_des3_ede`, `eip93_alg_cbc_des3_ede`.  
Dependencies: only `struct eip93_alg_template`.  
Integration role: used by `eip93-main.c` for algorithm registration.  
Risks/study notes: no logic; just exports the DES-facing algorithm surface.
