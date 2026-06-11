# Research: sources/bpf-next/drivers/crypto/ccree/cc_cipher.c

Source group: `group-001231-3c89a0b29c5f`
Grouped report: `Docs/researches/groups/group-001231-3c89a0b29c5f_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_cipher.c`
- Purpose: implements symmetric cipher support for CryptoCell skcipher algorithms, including AES, DES/3DES, SM4, XTS, CBC-CTS, CTR, OFB-like state handling, ESSIV, and protected-key variants.
- Important symbols: `struct cc_cipher_ctx` tracks mode, key type, DMA-mapped user key, protected-key metadata, and ESSIV fallback state; `cc_cipher_setkey()` handles normal keys, `cc_cipher_sethkey()` parses protected-key tokens, and `cc_cipher_process()` is the main per-request execution path.
- Descriptor builders: `cc_setup_state_desc()`, `cc_setup_key_desc()`, `cc_setup_xex_state_desc()`, `cc_setup_flow_desc()`, and `cc_setup_readiv_desc()` program the hardware pipeline; `cc_cipher_complete()` restores IV state and unmaps resources.
- Dependencies: `cc_buffer_mgr` for DMA/MLLI setup, `cc_request_mgr` for queueing, Linux crypto helpers for DES/XTS validation, and software `sha256`/fallback skcipher for ESSIV.
- Integration role: `cc_cipher_alloc()` registers the algorithm table during probe, filtered by hardware revision, security-disable state, and standards body support.
- Risks/study notes: ESSIV only runs natively for 256-bit AES and otherwise depends on an optional fallback tfm; protected keys are mode- and hardware-revision-restricted; CPP keys bypass some normal IV readback behavior; key-buffer sizing and DMA sync are mode-dependent, especially for ESSIV’s doubled key material.
