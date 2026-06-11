# Research: sources/bpf-next/drivers/nvme/common/auth.c

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvme/common/auth.c`
- Purpose: shared NVMe authentication primitives: DH group/hash lookup, key parsing, HMAC helpers, DH session-key derivation, and TLS PSK derivation helpers.
- Important symbols/config: `nvme_auth_get_seqnum()`, `nvme_auth_extract_key()`, `nvme_auth_hmac_*()`, `nvme_auth_transform_key()`, `nvme_auth_gen_session_key()`, `nvme_auth_generate_psk()`, `nvme_auth_generate_digest()`, `nvme_auth_derive_tls_psk()`.
- Dependencies/integration: uses crypto KPP/DH, SHA/HMAC helpers, base64, CRC32, and exports routines consumed by NVMe host authentication code and tests. The persisted/encoded key format expects `DHHC-1:<hash>:...`.
- Risks/study notes: sensitive buffers are usually wiped with `kfree_sensitive()`/`memzero_explicit()`. SHA-512 is supported for some DH-HMAC-CHAP operations but explicitly rejected for TLS PSK derivation/digest generation.
