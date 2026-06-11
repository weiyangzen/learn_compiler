# Research: sources/bpf-next/security/integrity/digsig.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/integrity/digsig.c`
Purpose: integrity subsystem keyring management and high-level digital signature verification dispatch.

Important symbols/configuration:
- Keyring cache: `static struct key *keyring[INTEGRITY_KEYRING_MAX]` with names in `keyring_name[]`.
- Lookup/init: `integrity_keyring_from_id`, `integrity_init_keyring`, `__integrity_init_keyring`.
- Verification entry points: `integrity_digsig_verify`, `integrity_modsig_verify`.
- Certificate loading: `integrity_load_x509`, `integrity_load_cert`.
- Restriction behavior depends on `CONFIG_INTEGRITY_TRUSTED_KEYRING` and `CONFIG_IMA_KEYRINGS_PERMIT_SIGNED_BY_BUILTIN_OR_SECONDARY`.

Dependencies:
- Uses kernel keyrings, asymmetric key types, modsig helpers, kernel file reading, and system keyring restriction helpers.

Integration role:
- Central trust/key distribution layer used by EVM and IMA for signature verification.

Risks:
- Keyring restriction policy is configuration-sensitive and security-critical.
- Lazy keyring lookup caches `request_key()` results; error handling leaves NULL on failure and retries later.

Study notes:
- Signature version dispatch is based on `sig[1]`: v1 legacy, v2 regular asymmetric, v3 file-id-based asymmetric.
