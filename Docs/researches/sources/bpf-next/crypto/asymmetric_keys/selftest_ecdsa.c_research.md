# Research: sources/bpf-next/crypto/asymmetric_keys/selftest_ecdsa.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/selftest_ecdsa.c`
- Purpose: embeds ECDSA-based X.509 cert, detached content, and PKCS#7 signature test vectors for the self-test harness.
- Important symbols: `certs_selftest_ecdsa_keys`, `certs_selftest_ecdsa_data`, and `certs_selftest_ecdsa_sig` are `__initconst`; `fips_signature_selftest_ecdsa()` passes them to the common helper with label `"ECDSA"`.
- Dependencies/integration: consumed only by `selftest.c` when `CONFIG_FIPS_SIGNATURE_SELFTEST_ECDSA` is enabled.
- Risks: test coverage is limited to the included curve/signature/hash combination shown in comments (P-256 ECDSA with SHA-256).
- Study notes: useful as compact real-world PKCS#7/X.509 sample blobs for tracing parser behavior.
