# Research: sources/bpf-next/security/keys/encrypted-keys/encrypted.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/keys/encrypted-keys/encrypted.c`
- Purpose: implements the `encrypted` key type, supporting new/load/update flows, optional eCryptfs/enc32 formats, master keys from trusted/user key types, AES-CBC encryption, and HMAC integrity.
- Important symbols: command/format token parsers (`datablob_parse()`), `encrypted_key_alloc()`, `encrypted_init()`, `encrypted_key_decrypt()`, `derived_key_encrypt()/decrypt()`, HMAC helpers, `request_master_key()`, key-type ops `encrypted_instantiate()`, `encrypted_update()`, `encrypted_read()`, `encrypted_destroy()`, and `key_type_encrypted`.
- Dependencies/config: crypto AES/SHA-256/skcipher, trusted/user key types, optional `CONFIG_USER_DECRYPTED_DATA`, eCryptfs helpers, RCU payload replacement, and random bytes.
- Integration role: user-facing encrypted key material container whose at-rest representation is wrapped by a trusted or user master key.
- Risks/study notes: security behavior changes materially when `user_decrypted_data` is enabled; format strings and datablob layout are ABI-like; HMAC verification can intentionally exclude the format field in one compatibility path (`format == NULL` case), worth studying when analyzing backward compatibility.
