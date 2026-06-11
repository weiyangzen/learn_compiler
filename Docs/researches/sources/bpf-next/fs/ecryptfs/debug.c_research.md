# Research: sources/bpf-next/fs/ecryptfs/debug.c

Source group: `group-003562-6a4e9e358027`
Grouped report: `Docs/researches/groups/group-003562-6a4e9e358027_research.md`

## `sources/bpf-next/fs/ecryptfs/debug.c`
- Purpose: debug-only dumping helpers for auth tokens and raw buffers.
- Important symbols/configuration: `ecryptfs_dump_auth_tok()` prints token type, salt, signature, session-key flags, and optionally decrypted/encrypted key bytes; `ecryptfs_dump_hex()` gates hex dumps on `ecryptfs_verbosity >= 1`.
- Dependencies: `ecryptfs_auth_tok` layout and constants from `ecryptfs_kernel.h`, `print_hex_dump()`, and `ecryptfs_to_hex()`.
- Integration role: used by crypto/keystore paths when verbose logging is enabled, especially around session-key generation and decryption.
- Risks: explicitly leaks highly sensitive key material to kernel logs when verbosity is enabled.
- Study notes: this file is operationally small but important for understanding why `main.c` warns that secret values can enter syslog.
