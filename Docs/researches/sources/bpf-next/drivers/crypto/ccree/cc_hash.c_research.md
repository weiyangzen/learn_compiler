# Research: sources/bpf-next/drivers/crypto/ccree/cc_hash.c

Source group: `group-001232-d614cdb861de`
Grouped report: `Docs/researches/groups/group-001232-d614cdb861de_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_hash.c`
- Purpose: main CryptoCell async hash/MAC implementation. It wires Linux `ahash` operations to hardware descriptor sequences for plain hash, HMAC, AES-XCBC-MAC, and AES-CMAC, plus SRAM initialization and algorithm registration.
- Important symbols: `struct cc_hash_ctx` is the per-tfm state with cached initial/intermediate digests, mapped DMA buffers, key material, algorithm mode, and HMAC/MAC flags. `struct ahash_req_ctx` comes from `cc_hash.h` and holds per-request buffers and DMA state. `driver_hash[]` is the algorithm template table that drives registration.
- Core flow: `cc_hash_init()` seeds request state, `cc_hash_update()` restores digest/length and persists updated state, `cc_do_finup()` handles both `final` and `finup`, and `cc_hash_digest()` builds the one-shot path. MAC paths parallel this via `cc_mac_update/final/finup/digest`.
- Hardware integration: descriptors are built with helpers from `cc_hw_queue_defs.h`; requests are submitted through `cc_send_request()` / `cc_send_sync_request()`. Initial digest constants and hash-length constants are copied into on-device SRAM via `cc_init_hash_sram()` and later addressed with `cc_larval_digest_addr()` / `cc_digest_len_addr()`.
- Key setup: `cc_hash_setkey()` derives HMAC ipad/opad states in hardware, including hashing oversized keys first. `cc_xcbc_setkey()` derives K1/K2/K3 by AES-encrypting fixed constants. `cc_cmac_setkey()` just stages the AES key into the mapped scratch buffer for later descriptor setup.
- Registration role: `cc_hash_alloc()` allocates SRAM, initializes constants, then registers keyed and unkeyed `ahash` algorithms subject to `min_hw_rev` and `std_body`. SHA-384/512 and SM3 are revision-gated.
- Risks: DMA mapping/unmapping and sync ordering are dense and easy to regress; endianness is algorithm-specific (`cc_set_endianity()`); `cc_hash_import()` trusts imported internal state except for a magic and partial-buffer length; `cc_pm_resume()` later reinitializes hash SRAM, so SRAM contents are a hard runtime dependency.
- Notable visible edge case: `cc_cmac_setkey()` zero-pads 24-byte AES keys to 32 bytes in CPU memory but only syncs `keylen` bytes back to device, which is a plausible cache-coherency bug for the padded tail.
- Study notes: trace `cc_set_desc()` together with buffer-manager mapping helpers to understand how DLLI vs MLLI requests are encoded. For HMAC finalization, study `cc_fin_hmac()` carefully; it switches from inner digest state to opad state and re-hashes the inner digest.
