# Research: sources/bpf-next/crypto/cts.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/cts.c`
- Purpose: implements CBC Ciphertext Stealing as the `cts` skcipher template for messages that are at least one block but not necessarily block-multiple.
- Important symbols/configuration: `crypto_cts_encrypt()`/`decrypt()` split the last two blocks around `rctx->offset`; `cts_cbc_encrypt()` and `cts_cbc_decrypt()` do the RFC2040/rfc3962 tail reshuffling; template creation enforces child `ivsize == blocksize` and child algorithm name prefix `"cbc("`.
- Dependencies/integration: wraps a spawned CBC skcipher, uses scatterwalk/scatterlist surgery to patch the tail in place, and forwards callbacks through embedded `subreq`.
- Risks/study notes: fails for `cryptlen < blocksize`; request-context layout is hand-packed with child reqsize plus aligned scratch space, so size calculations matter; because it assumes CBC semantics by name prefix, it is tightly coupled to naming conventions; trace encrypt/decrypt with a two-block-plus-tail example.
