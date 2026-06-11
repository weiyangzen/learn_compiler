# Research: sources/bpf-next/security/keys/big_key.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/keys/big_key.c`
- Purpose: implements the `big_key` key type for large payloads, storing small values in memory and large values in encrypted shmem files.
- Important symbols: `struct big_key_payload`; `BIG_KEY_FILE_THRESHOLD`; `key_type_big_key`; lifecycle ops `big_key_preparse()`, `big_key_free_preparse()`, `big_key_revoke()`, `big_key_destroy()`, `big_key_update()`, `big_key_read()`, `big_key_describe()`.
- Dependencies/config: shmem helpers, ChaCha20-Poly1305, random key generation, generic key instantiation, and key payload quota APIs.
- Integration role: scalable key payload storage with swappable backing for large blobs.
- Risks/study notes: file-backed content is encrypted with a per-key random key and fixed zero nonce, safe only because a fresh random key is used and updates recreate payload state; revoke truncates backing file to zero for large payloads.
