# Research: sources/bpf-next/security/keys/encrypted-keys/ecryptfs_format.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/keys/encrypted-keys/ecryptfs_format.c`
- Purpose: helper routines for formatting encrypted keys as eCryptfs auth tokens.
- Important symbols: `ecryptfs_get_auth_tok_key()`, `ecryptfs_get_versions()`, `ecryptfs_fill_auth_tok()`.
- Dependencies/config: `linux/ecryptfs.h` structures and constants; exported symbols suggest reuse outside this directory.
- Integration role: adapts encrypted-key payloads to the on-kernel eCryptfs token format.
- Risks/study notes: hash algorithm is hardcoded to SHA-512 in a TODO-noted path; some auth token fields are intentionally left for later kernel-side initialization/encryption.
