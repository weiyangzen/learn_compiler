# Research: sources/bpf-next/include/linux/digsig.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/digsig.h`
Purpose: minimal digital-signature verification API plus wire-format headers for public keys and signatures. It is guarded by `CONFIG_SIGNATURE`.

Important symbols: `enum pubkey_algo`, `enum digest_algo`, packed `struct pubkey_hdr`, packed `struct signature_hdr`, and `digsig_verify()`. Dependencies are `struct key` and keyring infrastructure.

Integration role: consumers can pass a keyring, signature blob, and digest blob into `digsig_verify()` without knowing the implementation details. Risks: algorithm enums are tiny (`RSA`, `SHA1`, `SHA256` only here), structs are packed variable-length formats with `mpi[]`, and the disabled-config stub returns `-EOPNOTSUPP`.

Study notes: this header is interface-focused; parsing and trust policy are not visible, so any format validation assumptions must come from implementation code elsewhere.
