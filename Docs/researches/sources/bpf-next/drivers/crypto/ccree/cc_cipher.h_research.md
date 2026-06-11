# Research: sources/bpf-next/drivers/crypto/ccree/cc_cipher.h

Source group: `group-001231-3c89a0b29c5f`
Grouped report: `Docs/researches/groups/group-001231-3c89a0b29c5f_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_cipher.h`
- Purpose: declares skcipher request context and the protected-key token ABI.
- Important symbols: `struct cipher_req_ctx` stores async metadata, DMA buffer mode, MLLI counts, copied IV, and MLLI allocation state; `struct cc_hkey_info` is the packed token consumed by `cc_cipher_sethkey()`.
- Integration role: shared between `cc_cipher.c` and `cc_buffer_mgr.c` for request setup/unmap.
- Risks/study notes: `CC_HW_KEY_SIZE` is ABI-relevant because protected-key requests must match this exact packed structure layout.
