# Research: sources/bpf-next/drivers/nvme/common/tests/auth_kunit.c

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvme/common/tests/auth_kunit.c`
- Purpose: KUnit coverage for TLS PSK derivation helpers in the common auth layer.
- Important symbols/config: `test_nvme_auth_derive_tls_psk()`, cases for SHA-256, SHA-384, and SHA-512, helper `kunit_add_kfree_action()`.
- Dependencies/integration: exercises `nvme_auth_generate_psk()`, `nvme_auth_generate_digest()`, and `nvme_auth_derive_tls_psk()` with fixed vectors.
- Risks/study notes: the SHA-512 case intentionally asserts that digest generation is unsupported (`-EINVAL`), so the test documents a current capability boundary rather than full algorithm parity.
