# Research: sources/bpf-next/fs/crypto/fname.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/crypto/fname.c`
Purpose: filename encryption/decryption and no-key name presentation for encrypted directories. Important symbols: `fscrypt_fname_encrypt()`, `fname_decrypt()`, `fscrypt_fname_encrypted_size()`, `fscrypt_fname_disk_to_usr()`, `fscrypt_setup_filename()`, `fscrypt_match_name()`, `fscrypt_fname_siphash()`, `fscrypt_d_revalidate()`, and `struct fscrypt_nokey_name` encoding. Dependencies are skcipher filename encryption, base64url encoding, SHA-256 for long no-key names, qstr helpers, and fscrypt key/policy state on the inode. Integration role: bridges user-visible names, on-disk ciphertext names, and lookup semantics when keys are absent; study notes include minimum encrypted filename size/padding, special handling of `.`/`..`, and the fact that very long no-key lookups may match via prefix+SHA256 rather than full ciphertext.
