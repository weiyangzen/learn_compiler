# Research: sources/bpf-next/fs/crypto/inline_crypt.c

Source group: `group-003558-c579cd41dcdf`
Grouped report: `Docs/researches/groups/group-003558-c579cd41dcdf_research.md`

## `sources/bpf-next/fs/crypto/inline_crypt.c`
- Purpose: chooses and manages blk-crypto “inline encryption” instead of filesystem-layer crypto when supported.
- Important symbols: `fscrypt_select_encryption_impl()`, `fscrypt_prepare_inline_crypt_key()`, `fscrypt_destroy_inline_crypt_key()`, `fscrypt_derive_sw_secret()`, `fscrypt_set_bio_crypt_ctx()`, `fscrypt_mergeable_bio()`, `fscrypt_dio_supported()`, `fscrypt_limit_io_blocks()`.
- Behavior: checks mount/config prerequisites (`SB_INLINECRYPT`, regular-file only, supported blk mode, IV-policy constraints), builds `blk_crypto_config`, verifies all backing devices, starts key usage on each device, and publishes `prep_key->blk_key` with release semantics.
- Dependencies: blk-crypto API, superblock `s_cop->get_devices`, fscrypt policy flags, IV generation (`fscrypt_generate_iv()`), inode encryption info.
- Integration role: bridges fscrypt key/policy state into block-layer encryption contexts and DUN generation, enabling direct I/O and bio submission paths to use hardware/native inline crypto.
- Risks/study notes: `IV_INO_LBLK_32` has explicit exclusions for non-`PAGE_SIZE` block sizes and DUN wrap handling; device enumeration/startup failure leaves inline crypto disabled but returns no “fallback selected” state besides `ci_inlinecrypt`. Concurrency around prepared per-mode keys relies on acquire/release pairing.
