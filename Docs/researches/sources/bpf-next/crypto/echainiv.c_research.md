# Research: sources/bpf-next/crypto/echainiv.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/echainiv.c`
- Purpose: AEAD geniv template that derives IVs by mixing a sequence number with a salt and encrypting/embedding the result, mainly for CBC-style authenc usage.
- Important symbols/configuration: `echainiv_encrypt()` copies source to destination when needed, extracts a big-endian sequence number from the tail of the caller IV, zeroes/rebuilds the IV from ciphertext/AAD data and `ctx->salt`, then encrypts via child AEAD; `echainiv_decrypt()` pulls the embedded IV back out of the AAD region before delegating.
- Dependencies/integration: relies on `aead_geniv_alloc()`, `aead_geniv_ctx`, scatterwalk copy helpers, and the child AEAD contract used by `authenc`.
- Risks/study notes: template only accepts nonzero IV sizes that are multiples of `sizeof(u64)`; comments explicitly say it assumes “authenticate after encrypt” constructions; the IV derivation logic is specialized and worth tracing with exact buffer layouts from `aead_request`.
