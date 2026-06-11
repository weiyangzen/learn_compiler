# Research: sources/bpf-next/crypto/ecdsa-p1363.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/ecdsa-p1363.c`
- Purpose: signature-format adapter template that exposes an existing ECDSA verifier under IEEE P1363 raw `r || s` encoding.
- Important symbols/configuration: `ecdsa_p1363_ctx` stores a spawned child `crypto_sig`; `ecdsa_p1363_verify()` derives `keylen` from child key size, splits the input into two fixed-width big-endian integers, converts them with `ecc_digits_from_bytes()`, then forwards a `struct ecdsa_raw_sig` to the child verifier.
- Dependencies/integration: requires a child `sig` algorithm whose `cra_name` starts with `"ecdsa"`; template wiring forwards key size, digest size, max signature size, and pubkey setup to the child.
- Risks/study notes: verification rejects any non-exact `2 * keylen` input length; only verify path exists here, no signing; pair this with `ecdsa.c` and `ecdsa-x962.c` to see how the same core verifier is exposed under different encodings.
