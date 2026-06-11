# Research: sources/bpf-next/crypto/asymmetric_keys/selftest.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/selftest.c`
- Purpose: FIPS-oriented self-test harness for X.509 + PKCS#7 verification using built-in certificate, data, and signature blobs.
- Important symbols: `fips_signature_selftest()` allocates a temporary keyring, loads certificates via `x509_load_certificate_list()`, parses the PKCS#7 blob, supplies detached data, runs `pkcs7_verify()`, then `pkcs7_validate_trust()`, and panics on failure; `fips_signature_selftest_init()` runs RSA and ECDSA variants at `late_initcall`.
- Dependencies/integration: depends on `selftest_rsa.c`, `selftest_ecdsa.c`, X.509 loading, and PKCS#7 verification APIs.
- Risks: failures are fatal (`panic()`), which is expected for FIPS self-tests but operationally significant; keyring allocation uses privileged credentials/permissions assumptions.
- Study notes: this is an end-to-end verifier test, not a unit test of individual parser helpers.
