# Research: sources/bpf-next/fs/ubifs/auth.c

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/ubifs/auth.c`
- Purpose: UBIFS authentication helpers for node hashing, HMAC generation/verification, PKCS#7 superblock signature verification, and crypto/key initialization.
- Important symbols: `__ubifs_node_calc_hash()` hashes full UBIFS nodes by on-node `len`; `ubifs_prepare_auth_node()` finalizes rolling hash state into an auth node HMAC; `ubifs_sb_verify_signature()` locates a `UBIFS_SIG_NODE` after the superblock and verifies PKCS#7; `ubifs_init_authentication()` resolves hash algorithm, requests a `logon` key, allocates hash/HMAC tfms, and seeds `c->log_hash`; `__ubifs_node_insert_hmac()` / `__ubifs_node_verify_hmac()` exclude magic/CRC/HMAC field itself from HMAC coverage.
- Dependencies: kernel crypto shash API, keyring API, PKCS#7 verification, UBIFS scanning and logging helpers.
- Integration role: provides the cryptographic primitives and setup used when UBIFS authentication is enabled by mount/superblock configuration.
- Risks: strict algorithm/key sizing checks; wrong key type or revoked key fail mount/init. HMAC coverage rules are subtle and tied to node layout offsets.
- Study notes: distinguish plain hash checking from HMAC checking and from superblock signature verification; they protect different trust boundaries.
