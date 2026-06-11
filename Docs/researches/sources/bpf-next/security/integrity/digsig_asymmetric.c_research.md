# Research: sources/bpf-next/security/integrity/digsig_asymmetric.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/integrity/digsig_asymmetric.c`
Purpose: asymmetric signature verification backend used by the integrity subsystem.

Important symbols/configuration:
- `request_asymmetric_key()` resolves key IDs like `id:%08x`, checks the blacklist keyring first, and searches either a specific keyring or global request path.
- `asymmetric_verify()` parses `signature_v2_hdr`, selects encoding based on public key algorithm, and calls `verify_signature()`.
- `calc_file_id_hash()` and `asymmetric_verify_v3()` implement version-3 IMA/EVM signatures that sign an `ima_file_id` hash rather than raw digest bytes.

Dependencies:
- Uses asymmetric keys, public-key crypto, hash algorithm tables, and blacklist keyring helpers.

Integration role:
- Supplies the algorithm-specific verification work beneath `integrity_digsig_verify()`.

Risks:
- Accepts only a known set of public-key encodings (`rsa`, `ecdsa-*`, `ecrdsa`).
- Signature header validation is strict; malformed sizes or unsupported algorithms fail early.
- V3 verification depends on exact `ima_file_id` layout and allowed xattr types.

Study notes:
- The main conceptual split is direct digest signature (v2) vs “hash of file-id structure” signature (v3).
