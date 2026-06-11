# Research: sources/bpf-next/fs/crypto/bio.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/crypto/bio.c`
Purpose: block-device-side fscrypt helpers for decrypting completed bios and zeroing encrypted ranges. Important symbols: `fscrypt_decrypt_bio()`, `fscrypt_zeroout_range()`, inline-crypto path `fscrypt_zeroout_range_inline_crypt()`, and completion tracking via `struct fscrypt_zero_done`. Dependencies are bio iteration, zero-page bios, fscrypt bio crypto context helpers, and per-inode crypto info (`ci_data_unit_bits`). Integration role: supports filesystems that store encrypted file contents on block devices; study notes include asynchronous inline-crypto zeroing with completions and the non-inline path’s use of bounce pages plus per-data-unit encryption.
