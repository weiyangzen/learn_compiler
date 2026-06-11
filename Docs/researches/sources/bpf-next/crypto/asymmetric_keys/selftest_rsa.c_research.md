# Research: sources/bpf-next/crypto/asymmetric_keys/selftest_rsa.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/selftest_rsa.c`
- Purpose: embeds RSA-based X.509 cert, detached content, and PKCS#7 signature test vectors for the self-test harness.
- Important symbols: `certs_selftest_rsa_keys`, `certs_selftest_rsa_data`, and `certs_selftest_rsa_sig`; `fips_signature_selftest_rsa()` invokes the shared helper with label `"RSA"`.
- Dependencies/integration: built when `CONFIG_FIPS_SIGNATURE_SELFTEST_RSA` is enabled and called from `selftest.c`.
- Risks: only exercises the commented profile, RSA PKCS#1 v1.5 with SHA-256, so it is not broad algorithm coverage by itself.
- Study notes: the large embedded 4096-bit certificate/signature blobs are pure fixture data; no parsing logic lives here.
