# Research: sources/bpf-next/net/mptcp/crypto_test.c

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/crypto_test.c`
- Purpose: KUnit coverage for `mptcp_crypto_hmac_sha()` using fixed test vectors.
- Important symbols/config: `tests[]` provides hex-encoded key/message/result fixtures; `mptcp_crypto_test_basic()` reconstructs two 64-bit keys plus two 32-bit nonces and checks the resulting 32-byte HMAC rendered as hex.
- Dependencies: KUnit and `protocol.h` declarations for the crypto helper.
- Integration role: development-time regression test for MPTCP crypto correctness.
- Risks/study notes: the fixture data is stored as ASCII bytes, then reinterpreted with endian casts, so reading it carefully is necessary; comments note RFC 4231 vectors were not reusable due to MPTCP size constraints.
