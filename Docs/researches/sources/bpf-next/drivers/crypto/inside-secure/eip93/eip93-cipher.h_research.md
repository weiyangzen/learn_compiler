# Research: sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-cipher.h

Source group: `group-001237-d7fd4e9b8c75`
Grouped report: `Docs/researches/groups/group-001237-d7fd4e9b8c75_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-cipher.h`
Purpose: common runtime structs and APIs shared by EIP93 cipher and AEAD code.  
Important symbols/configuration: `struct eip93_crypto_ctx`, `struct eip93_cipher_reqctx`, and prototypes for `check_valid_request()`, `eip93_send_req()`, `eip93_unmap_dma()`, `eip93_handle_result()`.  
Dependencies: includes `eip93-main.h` for core device, descriptor, and algorithm definitions.  
Integration role: this is the central request/ctx ABI between `eip93-cipher.c`, `eip93-aead.c`, and `eip93-common.c`.  
Risks/study notes: `eip93_crypto_ctx` mixes per-TFM state for plain ciphers and AEAD, including mutable SA metadata such as `assoclen` and `authsize`, so shared-state correctness matters.
