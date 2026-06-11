# Research: sources/bpf-next/include/crypto/internal/des.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/des.h`
DES/3DES key validation helpers, especially weak-key and FIPS-mode enforcement. `crypto_des_verify_key()` checks single DES via `des_expand_key()`, while `des3_ede_verify_key()` rejects degenerate 3DES key relationships and clears temporary key material. Integration role is shared policy enforcement for skcipher/AEAD setkey paths; study the distinction between `-ENOKEY` and `-EINVAL` and the stricter FIPS behavior.
