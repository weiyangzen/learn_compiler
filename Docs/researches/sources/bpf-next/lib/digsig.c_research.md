# Research: sources/bpf-next/lib/digsig.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/digsig.c`
- Purpose: verifies RSA digital signatures against user key payloads, hashing data plus signature header with SHA-1.
- Important symbols: `pkcs_1_v1_5_decode_emsa`, `digsig_verify_rsa`, public `digsig_verify`.
- Dependencies/configuration: uses keyrings/user keys, MPI big-integer APIs, SHA-1, and `struct pubkey_hdr` / `struct signature_hdr` from `<linux/digsig.h>`.
- Integration role: finds a user key by hex keyid, parses RSA public key MPIs from the key payload, performs RSA public exponentiation on the signature, PKCS#1 v1.5-decodes the result, and compares it to the computed SHA-1 hash.
- Risks/study notes: visible implementation supports only RSA with SHA-1 and expects version/algo/layout-specific key payloads; error handling normalizes most failures to `-EINVAL`, which hides cause specificity from callers.
