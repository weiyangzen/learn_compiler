# Research: sources/bpf-next/drivers/crypto/ccree/cc_aead.c

Source group: `group-001231-3c89a0b29c5f`
Grouped report: `Docs/researches/groups/group-001231-3c89a0b29c5f_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_aead.c`
- Purpose: implements CryptoCell AEAD support for the Linux crypto API, covering authenc(HMAC-SHA1/SHA256 + AES/3DES), XCBC-based authenc, CCM, RFC4309 CCM, GCM, RFC4106 GCM, and RFC4543 GMAC-style processing.
- Important symbols: `struct cc_aead_ctx` holds per-tfm keying/mode state and DMA-backed key material; `struct cc_aead_handle` owns per-driver AEAD registration state and SRAM workspace; `cc_aead_init()/cc_aead_exit()` allocate/free coherent key/auth buffers; `cc_aead_setkey()` splits authenc keys via `crypto_authenc_extractkeys()` and prepares HMAC/XCBC hardware state.
- Descriptor builders: `hmac_setkey()`, `xcbc_setkey()`, `cc_set_cipher_desc()`, `cc_set_hmac_desc()`, `cc_set_xcbc_desc()`, `cc_ccm()`, `cc_gcm()` assemble hardware sequences; `cc_proc_aead()` is the main request path and chooses single-pass vs double-pass based on `validate_data_size()`.
- Dependencies: tightly coupled to `cc_buffer_mgr` for request mapping/unmapping, `cc_request_mgr` for submission, `cc_hash` for larval digest/digest-length SRAM state, and `cc_sram_mgr` for scratch SRAM.
- Integration role: `cc_aead_alloc()` registers the AEAD algorithm table during driver probe, filtered by hardware revision and standards body; completion comes back through `cc_aead_complete()`, which restores IVs and verifies tags on decrypt.
- Risks/study notes: request behavior depends heavily on `aead_req_ctx` fields prepared by the buffer manager; decrypt failure zeroes plaintext with `sg_zero_buffer()` before returning `-EBADMSG`; RFC4309/RFC4106/RFC4543 wrappers rewrite IV/AAD semantics in-place; tag-copy logic for fragmented ICVs depends on `cc_copy_sg_portion()` offset semantics and is worth verifying carefully.
