# Research: sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-aead.c

Source group: `group-001237-d7fd4e9b8c75`
Grouped report: `Docs/researches/groups/group-001237-d7fd4e9b8c75_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-aead.c`
Purpose: implements EIP93 async AEAD `authenc` paths, mostly HMAC+{AES,DES,3DES} in CBC and HMAC+AES in RFC3686 CTR, plus request completion plumbing.  
Important symbols/configuration: `eip93_aead_setkey()`, `eip93_aead_setauthsize()`, `eip93_aead_encrypt()/decrypt()`, `eip93_aead_crypt()`, and the many `eip93_alg_template` instances that advertise Linux crypto names and driver names.  
Dependencies: Linux AEAD/authenc helpers, DES/AES key validators, `eip93_set_sa_record()`, `eip93_hmac_setkey()`, DMA helpers, descriptor submission via `eip93_send_req()`.  
Integration role: fills `struct sa_record` for combined cipher+hash offload, sets per-request `eip93_cipher_reqctx`, and relies on `eip93-main.c` for registration and interrupt-driven completion.  
Risks/study notes: decrypt mutates shared `ctx->sa_record` direction/copy bits and encrypt does not visibly restore them; SA record DMA mapping is done per request but only unmapped in `cra_exit`; AAD length is cached in `ctx->assoclen` and later requests with a different `assoclen` fail by design.
