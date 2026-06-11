# Research: sources/bpf-next/crypto/asymmetric_keys/selftest.h

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/selftest.h`
- Purpose: shared declaration header for the FIPS PKCS#7 signature self-tests.
- Important symbols: declares `fips_signature_selftest()` and feature-gated `fips_signature_selftest_rsa()` / `fips_signature_selftest_ecdsa()` with inline no-op fallbacks.
- Dependencies/integration: included by the self-test implementation and algorithm-specific data files.
- Risks: none beyond compile-time gating assumptions.
- Study notes: the no-op wrappers keep the central init path simple regardless of per-algorithm config.
