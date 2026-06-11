# Research: sources/bpf-next/crypto/authencesn.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/authencesn.c`
- Variant of `authenc` for IPsec extended sequence numbers, registered as `authencesn`. It keeps the same auth+encrypt composition model but rewrites associated data layout around the high 32 bits of the ESN using `crypto_authenc_esn_genicv()` and `crypto_authenc_esn_decrypt()`, with authsize validation in both `setauthsize` and template creation.
- Its integration role is RFC-style ESN handling without requiring callers to manually reshuffle the sequence number fields. Risks/study notes: the code mutates scatterlist-visible data in place while computing/verifying ICVs, requires `assoclen >= 8`, and has distinct in-place versus separate-src/dst paths that are easy to get wrong when auditing buffer semantics.
